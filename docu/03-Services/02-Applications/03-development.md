---
description: Development and staging stacks under dev/, covering Doco-CD discovery, storage isolation, host port exposure, and backup exclusions.
tags:
  - applications
  - development
  - staging
  - docker
---

# Development

All stacks under [`dev/`](https://github.com/elio42/homelab/tree/main/dev) are auto-discovered (`depth: 1`, `delete: true`, `remove_volumes: true`) by [Doco-CD](../01-Infrastructure/01-doco-cd.md) via the root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) and inherit [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env). Like `apps/` and `game-servers/`, the `dev` category declares `depends_on: [npm]`, even though no `dev/*` stack currently attaches to any [Nginx Proxy Manager](../01-Infrastructure/04-npm.md#per-stack-network-architecture) network or serves under `*.homelab.shadedtoucan.ch`. Because `npm` depends on [OpenBao](../01-Infrastructure/02-openbao.md), OpenBao is ready before `dev/` deploys, while an NPM deploy failure blocks this category too (see [NPM quirks](../01-Infrastructure/04-npm.md#quirks--caveats)).

Persistent container state is isolated from production under `${CONTAINER_DIR:?}/dev/<stack>/<volume>` (`/var/mnt/ssd-container/dev/...`), with disposable caches permitted under `${CACHE_DIR:?}/dev/<stack>/<volume>`. [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) applies the same CI checks to `dev/` as to `apps/`: fail-closed path variables, kebab-case stack/service/container/volume naming, SELinux relabeling rules, explicit allowlisting for any `${STORAGE_DIR:?}` mount, and rejection of moving image tags. Because [Samba](../01-Infrastructure/06-samba.md) exposes `${CONTAINER_DIR}` through the `Containers` share, dev stack configs can be inspected directly over SMB. Placeholder `0.0.0` tags are upgraded and digest-pinned directly to `main` by [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json), using the same patch/minor automerge rules as `apps/`.

Unlike production stacks in `apps/`, `dev/*` stacks stay off NPM by default (exposing host ports directly when active) and are omitted from `cd.doco.job.stop_services` in [`infra/backup/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml) ([Backups](../01-Infrastructure/07-backup.md#doco-cd-job-scheduling--two-stage-split)). Active dev containers therefore stay running through the `03:00` `backup-containers` job and will be snapshotted live once the pending `CONTAINER_DIR` / `STORAGE_DIR` backup overhaul lands (currently `infra/backup` mounts only `${STORAGE_DIR}`). Directories containing only `.gitkeep` and no `compose.yaml` are ignored by Doco-CD auto-discovery.

| Stack | Access / Host Ports | Status | OpenBao Secrets |
| --- | --- | --- | --- |
| [`jellyfin-dev`](https://github.com/elio42/homelab/tree/main/dev/jellyfin-dev) | `8098:8096/tcp` (no NPM) | Active (`unless-stopped`) | None |
| [`ovumcy-dev`](https://github.com/elio42/homelab/tree/main/dev/ovumcy-dev) | — | Inactive (`.gitkeep` only) | None |
| [`ovumcy-official`](https://github.com/elio42/homelab/tree/main/dev/ovumcy-official) | — | Inactive (`.gitkeep` only) | None |

## Jellyfin Dev

**Stack:** [`dev/jellyfin-dev`](https://github.com/elio42/homelab/tree/main/dev/jellyfin-dev) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/dev/jellyfin-dev/compose.yaml)) · **Upstream:** [`jellyfin/jellyfin`](https://github.com/jellyfin/jellyfin) ([docs](https://jellyfin.org/docs/))

Standalone Jellyfin test instance running alongside production [`apps/jellyfin`](./01-apps.md#jellyfin) for testing upgrades, plugins, and library changes without touching the production database or config. It runs as non-root `${APP_UID:?}:${APP_GID:?}` (`2000:2000`) with `TZ=${TZ:?}` and `restart: unless-stopped`, currently using the `jellyfin/jellyfin:0.0.0` placeholder tag so Renovate pins it to the current release on `main` (production `apps/jellyfin` is already digest-pinned).

The dev instance is intentionally kept off NPM and instead publishes `8098:8096` directly on the host (whereas production joins the external `jellyfin` NPM network with no published ports). No GPU or `/dev/dri` passthrough is configured, so transcoding runs on CPU.

State is split across three bind mounts:

- `${CONTAINER_DIR:?}/dev/jellyfin-dev/config:/config:Z` and `${CONTAINER_DIR:?}/dev/jellyfin-dev/cache:/cache:Z` keep config, SQLite state, and cache isolated on the container SSD with private SELinux relabeling (`:Z`). Like production, `/cache` lives on `CONTAINER_DIR` rather than `CACHE_DIR`.
- `${STORAGE_DIR:?}/Jellyfin_Media:/media:z` mounts the shared HDD media library (explicitly allowlisted for `dev/jellyfin-dev` in [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py)) with shared SELinux relabeling (`:z`) alongside `apps/jellyfin`, `apps/bittorrent`, and `apps/media-management`.

`/media` is mounted read-write (no `:ro` flag), matching production. Enabling media deletion, NFO/subtitle writes, or local metadata saving inside `jellyfin-dev` will modify the live `Jellyfin_Media` tree on disk. Unlike `apps/jellyfin`, `jellyfin-dev` is not stopped during the `03:00` `backup-containers` job. No `.doco-cd.yaml` or OpenBao secrets are configured.

## Ovumcy Dev

**Stack:** [`dev/ovumcy-dev`](https://github.com/elio42/homelab/tree/main/dev/ovumcy-dev)

Placeholder directory reserved for a development instance of Ovumcy. It currently contains only an empty `.gitkeep` file with no `compose.yaml` or `.doco-cd.yaml`, so Doco-CD auto-discovery ignores it and deploys nothing.

No NPM network exists for it in [`infra/npm/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml), and no `${STORAGE_DIR}` path is allowlisted in `validate-storage.py`. Committing a `compose.yaml` with `${CONTAINER_DIR:?}/dev/ovumcy-dev/<volume>` (`:Z`) mounts and a pinned or `0.0.0` image tag activates deployment automatically; if secrets are needed later, add a nested `.doco-cd.yaml` referencing `kv:secret:dev/ovumcy-dev` per the [OpenBao KV v2 path convention](../01-Infrastructure/02-openbao.md#kv-v2-path-convention).

## Ovumcy Official

**Stack:** [`dev/ovumcy-official`](https://github.com/elio42/homelab/tree/main/dev/ovumcy-official)

Placeholder directory reserved for the official/staging Ovumcy deployment alongside `ovumcy-dev`. It currently contains only an empty `.gitkeep` file with no `compose.yaml` or `.doco-cd.yaml`, so Doco-CD auto-discovery skips it and deploys nothing.

No NPM network, `validate-storage.py` storage allowlist entry, or OpenBao secrets are configured yet. When populated, it will follow the same `dev/` conventions (`${CONTAINER_DIR:?}/dev/ovumcy-official/<volume>` mounts and `kv:secret:dev/ovumcy-official` if secrets are required).
