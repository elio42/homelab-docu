---
description: System architecture, repository conventions, storage layout, network isolation, security baseline, and stack lifecycle for the homelab.
tags:
  - overview
  - architecture
  - docker
  - security
---

# Architecture

The homelab runs on a single immutable [uCore](https://github.com/ublue-os/ucore) (Fedora CoreOS) host provisioned declaratively through [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane). Every workload is defined as a Docker Compose stack in the public [`elio42/homelab`](https://github.com/elio42/homelab) repository and reconciled every 60 seconds by [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md). Secrets live outside Git in a TPM 2.0-backed [OpenBao](../03-Services/01-Infrastructure/02-openbao.md) instance and are injected at deploy time. HTTP services sit behind [Nginx Proxy Manager](../03-Services/01-Infrastructure/04-npm.md) under `*.homelab.shadedtoucan.ch`, with SSO and forward authentication provided by [Authentik](../03-Services/01-Infrastructure/03-authentik.md).

```mermaid
flowchart LR
  git["GitHub<br/>elio42/homelab (main)"] -->|60s poll| doco["Doco-CD"]
  tpm["Host TPM 2.0<br/>systemd-creds"] -->|unseal key in RAM| bao["OpenBao<br/>KV v2 + Raft"]
  doco -->|fetch secrets<br/>host.docker.internal:8200| bao
  doco -->|deploy via docker.sock| npm["Nginx Proxy Manager<br/>*.homelab.shadedtoucan.ch"]
  doco -->|deploy via docker.sock| auth["Authentik<br/>OIDC / Forward Auth"]
  doco -->|deploy via docker.sock| stacks["App, Game & Dev Stacks"]
  client["LAN / WireGuard Client"] -->|HTTPS :443| npm
  npm -.->|forward auth| auth
  npm -->|per-stack bridge<br/>container_name:port| stacks
```

## Repository Layout & Compose Conventions

The root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) auto-discovers stacks one directory deep (`depth: 1`) across four categories: `infra`, `apps`, `game-servers`, and `dev`. Compose files stay close to their upstream samples—preserving service order, key order, `environment:` syntax (list vs. mapping), short vs. long syntax, and comments—and apply only the fixed conventions below instead of per-container snowflake tuning. When upstream updates its sample file, the diff applies mechanically.

When an image provides no official Compose file (only `docker run` examples or a custom stack), use mapping syntax for `environment:`, quote YAML-ambiguous values (`"TRUE"`, `"on"`, `"8"`), and order keys as `image`, `container_name`, `hostname`, `restart`, `user`, `network_mode`, `ports`, `environment`, `env_file`, `volumes`, `depends_on`, `healthcheck`, `deploy`, `networks`, then the rest. Services default to `restart: unless-stopped` unless upstream or a scheduled one-off job specifies otherwise.

CI enforces these conventions before merge through [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py), which runs four checks (`mounts`, `data-dir`, `selinux`, and `naming`). Every container image must also be pinned to a concrete version tag or digest; moving tags (`latest`, `stable`, `main`, `edge`, `nightly`, `rolling`) are rejected, and newly added images use a `0.0.0` placeholder replaced by [Renovate](../04-Updates/01-updates.md). Images that must upgrade in lockstep (such as Immich server and machine-learning) are pinned directly in `compose.yaml` rather than through a shared version variable, and grouped in `renovate.json`.

### Naming

Stack directories, service keys, container names, and host volume directories all use lowercase `kebab-case`. Stack names are globally unique across categories; test copies in `dev/` carry a `-dev` suffix.

| Stack Shape | Service Key | `container_name` | Example |
| --- | --- | --- | --- |
| Single-service stack | `<stack>` | `<stack>` | `jellyfin` → `jellyfin` |
| Multi-service stack (supporting roles) | `server`, `worker`, `database`, `cache`, `vpn`, `machine-learning` | `<stack>-<key>` | `immich` / `server` → `immich-server` |
| Multi-service stack (bundled apps) | App name (`sonarr`, `radarr`, `transmission`) | `<stack>-<key>` | `media-management` / `sonarr` → `media-management-sonarr` |

Every service sets `container_name` explicitly, except `infra/doco-cd`, which omits it so self-updates do not collide with the running container. [Nginx Proxy Manager](../03-Services/01-Infrastructure/04-npm.md) sits on multiple Docker networks where generic service keys like `server` or `vpn` repeat across stacks, so proxy hosts always target the unique `container_name`, never a service key. When renaming an upstream service key to fit this scheme, update its internal `depends_on`, `network_mode: service:<key>`, and backup `stop_services` (`<stack>/<key>`) references, and set the app's hostname variable if renaming breaks an upstream default (for example `REDIS_HOSTNAME=cache` in Immich).

### Environment & Fail-Closed Variables

Shared host paths, timezone, and the non-root UID/GID are single-sourced in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env), which `.doco-cd.yaml` passes into every discovered stack:

```dotenv
CONTAINER_DIR=/var/mnt/ssd-container
STORAGE_DIR=/var/mnt/hdd-storage
CACHE_DIR=/var/cache/containers
TZ=Europe/Zurich
APP_UID=2000
APP_GID=2000
```

CI rejects any duplicate definition or override of these variables in other `.env` files or `.doco-cd.yaml` blocks. Every variable from `homelab.env` and every secret resolved from [OpenBao](../03-Services/01-Infrastructure/02-openbao.md#kv-v2-path-convention) is referenced with fail-closed `${VAR:?}` syntax so Compose refuses to deploy when a path or secret is missing. Upstream defaults that are intentionally unset—such as Authentik's `${PG_USER:-authentik}` and `${PG_DB:-authentik}`—remain as upstream writes them.

Tracked non-secret environment files are named `<name>.env` (for example `immich.env`) rather than `.env`, because `.env` is gitignored and auto-loaded by Compose for variable interpolation. Note that defining `env_files` in a stack's nested `.doco-cd.yaml` replaces the category's inherited list instead of appending to it, so stacks with their own `<name>.env` must list `../../homelab.env` first.

### Timezone

[`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) symlinks host `/etc/localtime` to `Europe/Zurich`, and every service receives `TZ` (`${TZ:?}`) from `homelab.env` at upstream's position if already listed or as the first entry otherwise. Bind mounts of `/etc/localtime` are kept only where upstream includes them and are not added manually; when both are present, `TZ` takes precedence as long as the image includes `tzdata` (check with `docker exec <container> date` — UTC output means the image lacks `tzdata`).

## Storage Layout & Mount Protection

Host storage is split into four tiers separated by persistence, performance, and backup scope:

| Tier / Variable | Host Path | Backing Disk | Layout & Use |
| --- | --- | --- | --- |
| `CONTAINER_DIR` | `/var/mnt/ssd-container` | Container SSD | Strict `${CONTAINER_DIR:?}/<category>/<stack>/<volume>` layout (single kebab-case volume name) for persistent container state |
| `STORAGE_DIR` | `/var/mnt/hdd-storage` | Bulk HDD | Fixed top-level directories allowlisted per stack: `Data` ([Samba](../03-Services/01-Infrastructure/06-samba.md) + backups), `Immich` (uploads), `Jellyfin_Media` (media/downloads), `homepage` (read-only disk widget) |
| `CACHE_DIR` | `/var/cache/containers` | Boot SSD (rootfs) | Strict `${CACHE_DIR:?}/<category>/<stack>/<volume>` layout for disposable caches; excluded from backups |
| Local backup target | `/var/mnt/backup-array` | Dedicated backup disk | Mounted only by [Backups](../03-Services/01-Infrastructure/07-backup.md) for local media backup snapshots |

Files committed beside `compose.yaml` may be bind-mounted read-only (`./config.hcl:/openbao/config/config.hcl:ro,Z`). Named Docker volumes are limited to ephemeral caches (`restic-cache`) and external controller state (`doco-cd-data`). Any mount outside `CONTAINER_DIR/<category>/<stack>/<volume>` or `CACHE_DIR/<category>/<stack>/<volume>` requires an explicit entry in `STACK_ALLOWED_SOURCES` in `validate-storage.py`.

### Unmounted Filesystem Protection

If Docker starts while `/var/mnt/ssd-container` is unmounted, Docker automatically creates empty root-owned directories on the root filesystem and boots stateful stacks against blank data—leaving OpenBao uninitialized and databases empty. Two layers prevent this:

1. Systemd unit bindings in [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane): `docker.service` (`enabled: false`) and `docker.socket` both carry drop-ins with `BindsTo=var-mnt-ssd\x2dcontainer.mount` and `After=var-mnt-ssd\x2dcontainer.mount`, while `var-mnt-ssd\x2dcontainer.mount` carries `Wants=docker.service`. Docker cannot start—even through socket activation from a `docker` CLI command—unless the SSD is mounted, stops immediately if the mount goes away, and starts automatically when the mount comes up.
2. Immutable empty mountpoints: `chattr +i` is set on the unmounted `/var/mnt/*` directories on the root filesystem so no process can create files underneath a missing mount even if systemd ordering is bypassed.

`BindsTo=` was chosen over alternatives because `RequiresMountsFor=` does not stop Docker when a disk is unmounted outside systemd, `fstab` `x-systemd.*` options only bind in one direction, and defining the filesystem directly in Butane would require knowing the disk identifier before installation.

## Networking & Ingress Isolation

Rather than attaching every container to one flat reverse-proxy network, proxied stacks use a two-tier per-stack bridge network model described in detail in [Nginx Proxy Manager — Per-Stack Network Architecture](../03-Services/01-Infrastructure/04-npm.md#per-stack-network-architecture):

- Early infrastructure stacks ([OpenBao](../03-Services/01-Infrastructure/02-openbao.md), [Gotify](../03-Services/01-Infrastructure/08-gotify.md), and [Authentik](../03-Services/01-Infrastructure/03-authentik.md)) define and own their own `<stack>` networks and deploy before NPM (`infra/npm/.doco-cd.yaml` sets `depends_on: [openbao, gotify, authentik]`). NPM joins those networks as `external: true`. This list stays short, limited to core services where a failure requires manual intervention anyway.
- Application stacks proxied by NPM have their `<stack>` networks defined and owned in [`infra/npm/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml). Each application references its network as `external: true`, and the root `.doco-cd.yaml` sets `depends_on: [npm]` on `apps`, `game-servers`, and `dev`.

Because the application references its network as `external: true`, deployment fails closed if NPM has not created the network instead of silently creating an isolated network of its own, and a broken application stack cannot block NPM from starting. Only the HTTP-facing container joins `<stack>` (plus `default` when it needs to reach sibling containers); databases, caches, and workers stay on Compose's private `default` network. Stacks that NPM does not proxy declare no `networks:` block.

HTTP applications publish no host ports. The only services that publish ports or use host networking fall into four explicit categories:

- Development stacks under `dev/` ([Development](../03-Services/02-Applications/03-development.md)), which may publish ports directly for testing.
- Non-HTTP protocols: [Game Servers](../03-Services/02-Applications/02-game-servers.md), [Samba](../03-Services/01-Infrastructure/06-samba.md) (TCP `445`), and [WireGuard](../03-Services/01-Infrastructure/05-wireguard.md).
- Host-networked discovery apps (`network_mode: host`): Home Assistant, ESPHome, and UpSnap ([Apps](../03-Services/02-Applications/01-apps.md)), which need direct LAN access for mDNS, SSDP, and Wake-on-LAN.
- Host-local APIs: [OpenBao](../03-Services/01-Infrastructure/02-openbao.md) (`8200`, consumed by Doco-CD via `host.docker.internal`) and [Gotify](../03-Services/01-Infrastructure/08-gotify.md) (`9875`, consumed by local notification clients).

Cross-stack deployment order is controlled solely by Doco-CD `depends_on` (the order of documents in `.doco-cd.yaml` is ignored, and Compose `depends_on` only applies within a single stack). After a host reboot, Docker restarts `unless-stopped` containers directly and preserves existing Docker networks without waiting for Doco-CD.

## Security, Users & SELinux

### Non-Root Container Identity

`ucore-autorebase.butane` provisions a dedicated non-root user and group `apps` (`2000:2000`, `/sbin/nologin`, no home directory), exposed to Compose stacks as `${APP_UID:?}` and `${APP_GID:?}` via `homelab.env`. Every image follows one of three tiers, applied in order:

1. Images whose entrypoint supports `PUID`/`PGID` (or `UID`/`GID`) and fixes ownership itself (such as LinuxServer.io images and `itzg`): pass `APP_UID`/`APP_GID` as environment variables and do not set Compose `user:`, since `user:` bypasses the init chown step.
2. Images that run under a chosen `user:` or `UID`/`GID` without self-chown (`jellyfin`, `gotify`, `synapse`): set `APP_UID`/`APP_GID` and pre-create their host state directories owned by `2000:2000` during [host bootstrapping](./03-bootstrapping.md#2-mount-storage--pre-create-non-root-directories), because Docker creates missing bind-mount directories as `root:root 0755`.
3. All other images (those requiring root or a fixed internal UID such as Postgres): keep upstream defaults without custom wrappers.

All containers sharing `STORAGE_DIR/Jellyfin_Media` (Transmission, Sonarr, Radarr, Jellyfin) use tier 1 or tier 2 so read/write ownership matches across stacks.

### Daemon Hardening & Privilege Boundaries

`ucore-autorebase.butane` writes `/etc/docker/daemon.json` with `"no-new-privileges": true`, applying the restriction daemon-wide instead of repeating it in every `compose.yaml`. Any container that genuinely requires privilege escalation must opt out explicitly with `security_opt: [no-new-privileges:false]` and an inline comment.

Fedora's `docker.service` unit already passes `--selinux-enabled`, `--userland-proxy-path`, and `--init-path` as command-line flags. None of those options may be duplicated in `/etc/docker/daemon.json`, or `dockerd` refuses to start with a conflict error.

No stack runs `privileged: true`, and `cap_add` is used only for capabilities required by upstream. Access to `/var/run/docker.sock` is restricted to two allowlisted stacks: [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md) (for stack deployment) and the [Authentik](../03-Services/01-Infrastructure/03-authentik.md) worker (for outpost management).

:::warning Verify Host Security Defaults on the VM
Confirm on the live host that Docker runs with SELinux active (`docker info --format '{{.SecurityOptions}}'` lists `name=selinux`; `ps -eZ | grep container_t`) and that the daemon-wide `no-new-privileges` flag is enforced inside running containers (`docker exec <container> grep NoNewPrivs /proc/1/status` prints `1`).
:::

### SELinux Relabeling

Docker runs with SELinux enforcing on uCore, and bind mounts follow three rules verified by `validate-storage.py`:

- `:Z` applies a private, unshared SELinux label for bind mounts owned by a single container.
- `:z` applies a shared SELinux label for bind mounts accessed concurrently by multiple containers (such as `Jellyfin_Media`).
- Host system paths (`/etc/localtime`, `/run/dbus`, `/run/openbao/unseal.key`, `/var/run/docker.sock`) and top-level storage roots never receive `:z` or `:Z`, and CI fails if any Compose file attempts to relabel them.

`security_opt: [label=disable]` is limited strictly to three stacks that must access host system paths or read across container SELinux contexts: [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md), [Samba](../03-Services/01-Infrastructure/06-samba.md), and [Backups](../03-Services/01-Infrastructure/07-backup.md).

## Stack Lifecycle & Hibernation

Stacks are started, paused, hibernated, and removed declaratively through Git commits reconciled by [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md).

### Hibernating a Stack

To stop a stack temporarily without deleting its Compose definition from Git, add `destroy: true` to `<category>/<stack>/.doco-cd.yaml`:

```yaml
destroy: true
```

Doco-CD tears down the stack's containers and removes Compose-managed named and anonymous volumes (along with unused images by default), while leaving all host bind-mounted directories under `CONTAINER_DIR` and `STORAGE_DIR` untouched. Removing `destroy: true` and pushing to `main` recreates the stack against its existing data.

### Freezing Updates

To stop Doco-CD from reconciling a stack while keeping its running containers online, add `pause: true` to `<category>/<stack>/.doco-cd.yaml`. A paused stack does not block other stacks that list it in `depends_on`.

### Deleting a Stack

Every category in the root `.doco-cd.yaml` sets `delete: true` and `remove_volumes: true`. Removing a stack's directory from Git causes Doco-CD to stop and delete its containers as well as any Docker named or anonymous volumes. Neither `remove_volumes: true` nor `docker compose down -v` ever deletes host bind-mount directories; permanently removing persistent state under `CONTAINER_DIR` or `STORAGE_DIR` is always a deliberate manual step on the host.

## Adding a New Stack

1. Start from the project's official sample Compose file in `<category>/<stack>/compose.yaml` and apply the naming, image pinning (`:0.0.0` for new images), storage, timezone, user, and restart conventions above.
2. If proxied through NPM, add `<stack>` to both `services.npm.networks` and top-level `networks:` (`name: <stack>`) in [`infra/npm/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml), and reference it as `external: true` in the stack.
3. If the image runs under tier-2 non-root permissions without self-chown, add its host state directories to [Bootstrapping](./03-bootstrapping.md#2-mount-storage--pre-create-non-root-directories).
4. If the stack needs secrets, populate `secret/<category>/<stack>` in [OpenBao](../03-Services/01-Infrastructure/02-openbao.md#kv-v2-path-convention) and add `<category>/<stack>/.doco-cd.yaml` with `external_secrets_paths` (stacks under `infra/` always declare `name` and `depends_on` there as well).
5. If the stack holds stateful data requiring offline snapshots, add its `<stack>/<service>` entries to `cd.doco.job.stop_services` in [`infra/backup/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml).
6. Run the CI checks locally before pushing:

```bash
python3 .github/scripts/validate-storage.py mounts data-dir selinux naming
```
