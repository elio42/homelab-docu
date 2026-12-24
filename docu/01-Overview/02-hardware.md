---
description: Hardware layout for the primary homelab server, storage tiers, backup nodes, and external Ollama host.
tags:
  - overview
  - hardware
---

# Hardware

The homelab runs on a single primary server (`homelab42`) with a hardware TPM 2.0 module and three-tier local storage, plus a dedicated local media backup array. Nightly backups replicate to two Raspberry Pi nodes (`pinas` on the LAN and `osn` offsite over WireGuard), while LLM inference runs on a separate LAN host.

## Primary Server (`homelab42`)

`homelab42` runs uCore (`ghcr.io/ublue-os/ucore:stable`) and hosts all infrastructure and application containers.

| Component | Specification | Notes |
| --- | --- | --- |
| **CPU** | `TODO` | — |
| **Motherboard** | `TODO` | — |
| **Memory** | `TODO` | — |
| **Network** | `TODO` | — |
| **Case / PSU** | `TODO` | — |
| **TPM 2.0** | `TODO` | Required for [OpenBao](../03-Services/01-Infrastructure/02-openbao.md) static auto-unseal (`openbao-tpm-unseal.service` decrypts `/etc/openbao/unseal.key.cred` into `/run/openbao/unseal.key` on boot) |
| **GPU** | None configured (`TODO`) | No GPU passthrough is currently configured for [Jellyfin](../03-Services/02-Applications/01-apps.md#jellyfin) or [Immich](../03-Services/02-Applications/01-apps.md#immich) |

### Storage Drives

Storage mounts follow the layout in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) and [`infra/backup/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml).

| Tier | Mount Point | Env Variable | Purpose | Model / Capacity |
| --- | --- | --- | --- | --- |
| **Boot SSD** | `/`, `/var/cache/containers` | `CACHE_DIR` | uCore OS and disposable container caches (not backed up) | `TODO` |
| **Container SSD** | `/var/mnt/ssd-container` | `CONTAINER_DIR` | Persistent container state (`infra`, `apps`, `game-servers`, `dev`); `docker.service` and `docker.socket` bind to this mount | `TODO` |
| **Bulk HDD** | `/var/mnt/hdd-storage` | `STORAGE_DIR` | Samba share (`Data`), Immich uploads (`Immich`), Jellyfin/arr media (`Jellyfin_Media`), and read-only Homepage widget mount (`homepage`) | `TODO` |
| **Local Media Backup Array** | `/var/mnt/backup-array` | — | Dedicated local Restic repository (`/backup/jellyfin-repo`) for Jellyfin media ([Backups](../03-Services/01-Infrastructure/07-backup.md)) | `TODO` |

## Supporting Nodes

Additional machines referenced by the backup jobs and application configs:

| Node | Role | Connection | Hardware / Storage |
| --- | --- | --- | --- |
| **`pinas`** | Local Raspberry Pi receiving nightly SFTP Restic backups (`Container_Backup`, `Immich_Backup`, `Data_Backup`) ([Backups](../03-Services/01-Infrastructure/07-backup.md)) | LAN (SFTP) | `TODO` |
| **`osn`** | Offsite Raspberry Pi receiving nightly SFTP Restic backups (`Container_Backup`, `Immich_Backup`, `Data_Backup`) and running remote `osn-prune` maintenance ([Backups](../03-Services/01-Infrastructure/07-backup.md)) | WireGuard (SFTP / SSH) | `TODO` |
| **Ollama Host** (`192.168.0.100`) | External LAN machine running Ollama (`http://192.168.0.100:11434`) for [Open WebUI](../03-Services/02-Applications/01-apps.md#open-webui) | LAN (HTTP, port `11434`) | `TODO` |
