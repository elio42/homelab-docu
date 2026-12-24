---
description: GitOps controller reconciling Docker Compose stacks from the homelab Git repository.
tags:
  - infrastructure
  - gitops
  - docker
---

# Doco-CD

[Doco-CD](https://github.com/kimdre/doco-cd) is the GitOps controller that reconciles every Docker Compose stack in this homelab from the `main` branch of `elio42/homelab`. It polls the repository every 60 seconds, injects shared paths from `homelab.env` and resolves stack secrets from [OpenBao](./02-openbao.md). Stacks are deployed through the mounted host Docker socket. Once bootstrapped, it manages its own stack alongside the rest of the host.

| | |
| --- | --- |
| **Stack** | [`infra/doco-cd`](https://github.com/elio42/homelab/tree/main/infra/doco-cd) · [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) |
| **Upstream** | [kimdre/doco-cd](https://github.com/kimdre/doco-cd) ([docs](https://doco.cd/)) |
| **Access / Exposure** | Internal only — no published ports, no reverse proxy route |
| **Dependencies** | None to start (secret resolution at deploy time depends on [OpenBao](./02-openbao.md)) |

## Configuration & Design Notes

### Auto-Discovery & Shared Environment

The root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) declares four top-level categories: `infra`, `apps`, `game-servers`, and `dev`. Each category enables single-level auto-discovery (`depth: 1`) for `<category>/<stack>/compose.yaml` and passes [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) into every discovered stack:

```yaml
working_dir: apps
env_files:
  - ../../homelab.env
depends_on: [npm]
auto_discovery:
  enabled: true
  depth: 1
  delete: true
  remove_volumes: true
```

When a stack directory is removed from Git, `delete: true` and `remove_volumes: true` tear down its containers and remove Compose-managed named and anonymous volumes while leaving host bind mounts under `CONTAINER_DIR` and `STORAGE_DIR` untouched. See [Stack Lifecycle & Hibernation](../../01-Overview/01-architecture.md#stack-lifecycle--hibernation) for shutting down (`destroy: true`) or freezing (`pause: true`) stacks without removing them from Git.

### Deployment Ordering

Doco-CD deploys stacks in parallel (up to `MAX_CONCURRENT_DEPLOYMENTS`, default `4`) and ignores YAML document order in the root `.doco-cd.yaml`; only `depends_on` (which requires Doco-CD `>= 0.140`) enforces ordering. In the root `.doco-cd.yaml`, `apps`, `game-servers`, and `dev` all depend on `[npm]`, holding application deployments until [Nginx Proxy Manager](./04-npm.md) (NPM) is running and healthy.

Stacks under `infra` declare their own dependencies in `infra/<stack>/.doco-cd.yaml`:

- `doco-cd` and [OpenBao](./02-openbao.md) (`openbao`) have no dependencies so both always deploy first.
- [Authentik](./03-authentik.md), [Gotify](./08-gotify.md), [Backups](./07-backup.md), and [Samba](./06-samba.md) depend on `[openbao]` because they pull secrets from it.
- [NPM](./04-npm.md) depends on `[openbao, gotify, authentik]` because it attaches to the Docker networks owned by those stacks.

:::warning Verify `depends_on` Healthcheck Behavior
The Doco-CD v0.140 release notes state that `depends_on` does not wait for services to become healthy, while the source code polls until containers are `running` and `healthy` (and OpenBao, Gotify, and NPM currently define no healthchecks). Verify the actual behavior on the VM.
:::

### Polling Instead of Webhooks

[`infra/doco-cd/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/doco-cd/compose.yaml) uses outbound Git polling (`POLL_CONFIG`) against `https://github.com/elio42/homelab.git` on `refs/heads/main` every 60 seconds. Because the repository is public and polling is outbound-only, Doco-CD needs no published port, no reverse proxy entry on `homelab.shadedtoucan.ch`, no webhook secret, and no GitHub token.

### Self-Management

`SELF_UPDATE_ENABLED: "true"` lets Doco-CD reconcile [`infra/doco-cd`](https://github.com/elio42/homelab/tree/main/infra/doco-cd) from Git like any other stack. Image tags are pinned and updated via Renovate PRs, with major and minor updates under `infra/**` requiring manual review.

Two compose choices exist specifically so self-replacement works cleanly. First, `container_name` is omitted (an explicit exception to the repo's container naming convention) so Doco-CD does not collide with itself when recreating the container. Second, the `doco-cd-data` volume is marked `external: true` so the `/data` cache persists across the initial bootstrap run and subsequent self-updates.

### OpenBao Integration

Doco-CD is configured with `SECRET_PROVIDER: openbao`, reaching OpenBao at `http://host.docker.internal:8200` via `extra_hosts: host.docker.internal:host-gateway` and reading its token from `/run/secrets/openbao-token`. Connecting over the host gateway keeps Doco-CD off the `openbao` Docker network, which does not exist before OpenBao is deployed.

Stacks that need secrets declare `external_secrets_paths` in their `<category>/<stack>/.doco-cd.yaml`, matching their path in OpenBao's `secret` KV v2 mount:

```yaml
external_secrets_paths:
  - path: kv:secret:apps/immich
```

### Host & SELinux Setup

The service drops all Linux capabilities (`cap_drop: [ALL]`) and sets `security_opt: [label=disable]`. On Fedora CoreOS / uCore, SELinux confinement blocks access to `/var/run/docker.sock`, and host system paths under `/var/run/` and `/etc/` cannot be relabeled with `:z` or `:Z`.

Host provisioning ([`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane)) creates `/etc/doco-cd` (`0700`) and `/etc/doco-cd/secrets` (`0755`), and writes the placeholder value `uninitialized` to `/etc/doco-cd/secrets/openbao-token` (`0644`). Pre-seeding the file allows the read-only bind mount to resolve on first boot before OpenBao has been initialized.

## Secrets

Only one host-side secret file is required for Doco-CD itself; no GitHub credentials or webhook secrets are needed.

| Secret | Host Path | Container Path | Purpose |
| --- | --- | --- | --- |
| OpenBao access token | `/etc/doco-cd/secrets/openbao-token` | `/run/secrets/openbao-token` | Passed via `SECRET_PROVIDER_ACCESS_TOKEN_FILE` to authenticate against OpenBao and resolve `external_secrets_paths` |

## Manual Setup & Operations

### Initial Bootstrap

On a fresh host, create the external state volume and run a one-shot bootstrap container to deploy the pinned `infra/doco-cd` stack from Git:

```bash
sudo docker volume create doco-cd-data
sudo docker run --rm \
  --security-opt label=disable \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v doco-cd-data:/data \
  -e SELF_UPDATE_ENABLED=true \
  -e POLL_CONFIG='[{url: https://github.com/elio42/homelab.git, reference: refs/heads/main}]' \
  ghcr.io/kimdre/doco-cd:latest apply-self --bootstrap
```

Errors on secret-backed stacks during this first run are expected because OpenBao is not initialized yet. Because `apply-self --bootstrap` runs a normal poll using the root `.doco-cd.yaml`, it injects `homelab.env` (including `${TZ:?}`) and deploys `doco-cd` and `openbao` before exiting.

### Connecting OpenBao

After initializing OpenBao and enabling its `secret` KV v2 engine, write the OpenBao token to the host secret file:

```bash
echo -n "<OPENBAO_TOKEN>" | sudo tee /etc/doco-cd/secrets/openbao-token > /dev/null
```

Doco-CD re-reads the file on subsequent reconciliation runs without requiring a container restart.

## Quirks & Caveats

- Defining `env_files` in a stack's nested `.doco-cd.yaml` replaces the category's inherited list rather than appending to it. Any stack with its own `.env` file (for example `apps/immich`) must repeat `../../homelab.env` first. The same replacement behavior applies to `depends_on`.
- A missing stack name, duplicate entry, or cycle in `depends_on` causes Doco-CD to reject the entire reconciliation run. The repository's CI validator ([`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py)) checks `env_files` propagation, stack naming, and the `depends_on` graph before merge.
- On host reboots, `dockerd` restarts `unless-stopped` containers directly without Doco-CD or Compose `depends_on` orchestrating startup; Docker networks persist across reboots.
- In `ucore-autorebase.butane`, `docker.service` and `docker.socket` bind to `var-mnt-ssd\x2dcontainer.mount` (see [Architecture](../../01-Overview/01-architecture.md#unmounted-filesystem-protection)). If the container SSD does not mount, Docker and Doco-CD stay stopped instead of writing container state onto the root filesystem.
