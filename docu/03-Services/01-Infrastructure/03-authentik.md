---
description: Central SSO identity provider handling OIDC and reverse-proxy forward authentication.
tags:
  - infrastructure
  - authentication
  - sso
  - security
---

# Authentik

[Authentik](https://goauthentik.io/) is the homelab's central identity provider. It supplies OIDC/OAuth2 single sign-on for services with native identity integration and forward authentication through [Nginx Proxy Manager](./04-npm.md) for services without built-in access control. [Doco-CD](./01-doco-cd.md) deploys it early in the infrastructure stack after [OpenBao](./02-openbao.md) and before Nginx Proxy Manager.

| | |
| --- | --- |
| **Stack** | [`infra/authentik`](https://github.com/elio42/homelab/tree/main/infra/authentik) · [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/authentik/compose.yaml) |
| **Upstream** | [goauthentik/authentik](https://github.com/goauthentik/authentik) ([docs](https://docs.goauthentik.io/)) |
| **Access / Exposure** | No published host ports; proxied via [Nginx Proxy Manager](./04-npm.md) (`authentik-server:9000`) on `homelab.shadedtoucan.ch` |
| **Dependencies** | [OpenBao](./02-openbao.md) (`depends_on: [openbao]`); container SSD mount (`CONTAINER_DIR`) |

## Configuration & Design Notes

### Topology & Networking

[`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/authentik/compose.yaml) runs three containers: `database` (`authentik-database`, PostgreSQL 16 Alpine), `server` (`authentik-server`), and `worker` (`authentik-worker`). Both `server` and `worker` wait for `database`'s `pg_isready` healthcheck and set `shm_size: 512mb`. No separate Redis or Valkey container is deployed.

Authentik is one of the early infrastructure stacks that creates and owns its own Docker network (`authentik`). Nginx Proxy Manager declares `depends_on: [openbao, gotify, authentik]` and attaches to `authentik` as an external network. Inside the stack, only `server` joins both `authentik` and `default`, keeping `database` and `worker` isolated from the reverse proxy:

```yaml
# Only the server faces npm; `default` keeps it connected to the database.
networks:
  - authentik
  - default
```

### Storage, SELinux & Backups

All state lives on the container SSD under `${CONTAINER_DIR}/infra/authentik/` (`database`, `data`, `certs`, and `custom-templates`); no `CACHE_DIR` or `STORAGE_DIR` paths are mounted.

SELinux bind-mount labels reflect container sharing. The PostgreSQL data directory uses `:Z` (private) because only `database` accesses it, while `data` and `custom-templates` use `:z` (shared) because both `server` and `worker` mount the same host paths (`certs` also uses `:z` on `worker`).

During the nightly `backup-containers` job (`0 3 * * *`), the [backup stack](./07-backup.md#doco-cd-job-scheduling--two-stage-split) stops `authentik/database`, `authentik/server`, and `authentik/worker` via `cd.doco.job.stop_services` before running Restic so the PostgreSQL data directory and application state are snapshotted offline.

### Worker Socket Access & Telemetry

`worker` runs as `user: root` and mounts `/var/run/docker.sock:/var/run/docker.sock` (explicitly allowlisted for `infra/authentik` in [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py)) to support Docker-managed outposts and access to `/certs` and `/data`.

`AUTHENTIK_ERROR_REPORTING__ENABLED` is set to `"true"` on `server` and `worker` to report errors upstream. No SMTP/email environment variables are configured in `compose.yaml`.

### Image Pinning & PostgreSQL Updates

`database` stays on `docker.io/library/postgres:16-alpine` to match upstream's sample stack and avoid unexpected PostgreSQL data-directory incompatibilities. [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) disables major, minor, and patch updates for `postgres` under `infra/authentik/**` so Renovate only opens digest refreshes; version bumps are performed manually against Authentik's upgrade notes.

Major and minor image updates for `server` and `worker` under `infra/**` also require manual PR review rather than automerging.

## Secrets

[`infra/authentik/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/authentik/.doco-cd.yaml) loads secrets from `secret/infra/authentik` (`kv:secret:infra/authentik`) following the [OpenBao KV v2 path convention](./02-openbao.md#kv-v2-path-convention).

| Key | Requirement | Purpose |
| --- | --- | --- |
| `PG_PASS` | Required | PostgreSQL password passed to `database`, `server`, and `worker` |
| `AUTHENTIK_SECRET_KEY` | Required | Secret key used by `server` and `worker` for signing and encryption |
| `PG_DB` | Optional (default: `authentik`) | PostgreSQL database name |
| `PG_USER` | Optional (default: `authentik`) | PostgreSQL user name |

`PG_USER` and `PG_DB` keep the upstream Compose fallback syntax (`${VAR:-authentik}`) and are intentionally left unset in OpenBao so both stay on `authentik`. Do not set or change them after the database has been initialized: PostgreSQL only reads `POSTGRES_USER` and `POSTGRES_DB` when initializing an empty data directory.

## Manual Setup & Click-Ops

After the stack starts and Nginx Proxy Manager proxies a host on `homelab.shadedtoucan.ch` to `authentik-server:9000` (with WebSockets enabled), complete the initial admin account setup at `/if/flow/initial-setup/`.

Application integrations are managed in the Authentik admin UI rather than committed to Git: OIDC/OAuth2 providers for services with native SSO support, and Proxy providers backed by the embedded outpost for services gated via Nginx Proxy Manager forward auth. For provider, flow, policy, and outpost setup steps, follow the [upstream Authentik documentation](https://docs.goauthentik.io/).

## Quirks & Caveats

- `worker` mounts `/var/run/docker.sock` without `security_opt: [label=disable]`. On Fedora CoreOS / uCore with enforcing SELinux (as noted in [Doco-CD](./01-doco-cd.md)), confined containers cannot access the host Docker socket; Docker-managed outposts will fail unless SELinux confinement is relaxed for `worker`, whereas the embedded outpost runs inside `server` and does not require Docker socket access.
- `server` and `worker` currently use the placeholder image tag `ghcr.io/goauthentik/server:0.0.0` in `compose.yaml`. A rule in `renovate.json` replaces `0.0.0` tags with the latest pinned release and SHA256 digest when Renovate runs; deploying before Renovate pins the image will fail to pull.
- Because `data` and `custom-templates` are mounted by both `server` and `worker`, they must retain the shared `:z` SELinux label. Switching either mount to `:Z` blocks access from the other container.
- Because Renovate does not propose tag updates for `authentik-database`, upgrading PostgreSQL beyond `16-alpine` requires a manual database dump/restore or upgrade coordinated with Authentik's release notes.
