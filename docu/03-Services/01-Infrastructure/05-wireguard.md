---
description: Status and integration notes for WireGuard VPN connectivity in the homelab.
tags:
  - infrastructure
  - networking
  - vpn
---

# WireGuard

[WireGuard](https://www.wireguard.com/) is reserved under `infra/wireguard` for remote VPN access into the LAN and site-to-site connectivity to the offsite backup host. The stack is not yet implemented in `elio42/homelab`: no `compose.yaml`, `.doco-cd.yaml`, or host-level WireGuard unit has been committed yet.

| | |
| --- | --- |
| **Stack** | `infra/wireguard` (not yet committed to `main`) |
| **Upstream** | [WireGuard](https://www.wireguard.com/) ([quickstart](https://www.wireguard.com/quickstart/)) |
| **Access / Exposure** | Not deployed (intended for direct UDP port publishing; no Nginx Proxy Manager route on `homelab.shadedtoucan.ch`) |
| **Dependencies** | None defined yet |

## Configuration & Design Notes

### Current Repository State

`infra/wireguard/` contains no Compose definition or deployment descriptor, and [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) defines no WireGuard systemd units, kernel module configuration, sysctls, or firewall rules. [`infra/npm/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml) does not declare a `wireguard` network, and [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) carries no VPN variables.

Until a `compose.yaml` is added under `infra/wireguard/`, [Doco-CD](./01-doco-cd.md) does not deploy any WireGuard service.

### Existing WireGuard Touchpoints

The offsite backup scripts in [Backups](./07-backup.md) already assume a WireGuard link to the remote Raspberry Pi (`osn`). [`backup-containers.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/backup-containers.sh) labels the remote target `Offsite Pi over WireGuard (osn)` and pushes Restic backups to `sftp:osn:/Backups/Container_Backup` and `sftp:osn:/Backups/Immich_Backup`, while [`backup-data.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/backup-data.sh) pushes shared data to `sftp:osn:/Backups/Data_Backup` and runs remote Restic prune maintenance over SSH against `osn-prune`. Those containers only receive SSH keys and `~/.ssh/config` from [OpenBao](./02-openbao.md) (`secret/infra/backup`) and rely on host or router networking to route traffic to `osn`.

Separately, [BitTorrent](../02-Applications/01-apps.md#bittorrent) and [Media Management](../02-Applications/01-apps.md#media-management) each run a Gluetun sidecar (`bittorrent-vpn` and `media-management-vpn`) configured with `VPN_SERVICE_PROVIDER=protonvpn` and `VPN_TYPE=wireguard`. Those sidecars provide outbound commercial VPN tunnels scoped to their respective stacks and are independent of `infra/wireguard`.

### Constraints for Future Implementation

When `infra/wireguard/compose.yaml` is added, it will inherit the standard infrastructure rules:

- [Doco-CD](./01-doco-cd.md) auto-discovers `infra/<stack>/compose.yaml` (`depth: 1`) from the root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) and injects `homelab.env`. Stack-specific `depends_on` or `external_secrets_paths` belong in `infra/wireguard/.doco-cd.yaml`.
- [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) requires persistent bind mounts to live under `${CONTAINER_DIR:?}/infra/wireguard/<volume>` with kebab-case volume names. Mounting host system paths (such as `/lib/modules`) requires an explicit entry in `STACK_ALLOWED_SOURCES` and must not use SELinux `:z` or `:Z` relabeling.
- [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) sets `"no-new-privileges": true` in `/etc/docker/daemon.json`, and [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) requires manual PR review for major and minor image updates under `infra/**`.

## Secrets

`infra/wireguard` currently defines no OpenBao secrets and stores no keys on disk.

Once implemented, any secret-backed environment variables will follow the [OpenBao KV v2 path convention](./02-openbao.md#kv-v2-path-convention) at `secret/infra/wireguard` (referenced via `kv:secret:infra/wireguard` and `depends_on: [openbao]` in `infra/wireguard/.doco-cd.yaml`). WireGuard interface keys and peer configs persisted on disk will live under `${CONTAINER_DIR}/infra/wireguard/`.

## Quirks & Caveats

- Because Git does not track empty directories, `infra/wireguard` does not appear on `main` until a file is committed, and [Doco-CD](./01-doco-cd.md) skips directories without a `compose.yaml`.
- Offsite backup jobs in `infra/backup` already expect WireGuard reachability to `osn`. Until `infra/wireguard` or a host-level WireGuard interface is configured, reaching `osn` depends on WireGuard running outside the homelab host (for example on the LAN router).
- The `WIREGUARD_PRIVATE_KEY` secrets under `secret/apps/bittorrent` and `secret/apps/media-management` belong to per-stack ProtonVPN Gluetun sidecars, not to `infra/wireguard`.
