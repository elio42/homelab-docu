---
description: High-level backup strategy, storage tiers, intentional exclusions, and consistency model for the homelab.
tags:
  - backups
  - restic
  - disaster-recovery
---

# Backups

:::note
The automated backup stack ([`infra/backup`](../03-Services/01-Infrastructure/07-backup.md)) is still a draft undergoing redesign for the `ssd-container` (`/var/mnt/ssd-container`) / `hdd-storage` (`/var/mnt/hdd-storage`) split. Exact job paths and schedules may change as that rework lands.
:::

## Strategy & Targets

Nightly backups use Restic across three storage tiers, separating critical application state and personal data from bulk media that is too large for an offsite WAN link. Secrets in OpenBao sit outside the nightly Restic jobs and rely on separate Raft snapshots plus offline key material.

| Tier / Target | Location / Transport | Scope | Maintenance |
| --- | --- | --- | --- |
| Local SFTP (`pinas`) | LAN Raspberry Pi over SFTP | Container state, Immich uploads, shared `Data` | Managed on `pinas` |
| Offsite SFTP (`osn`) | Offsite Raspberry Pi over [WireGuard](../03-Services/01-Infrastructure/05-wireguard.md) | Container state, Immich uploads, shared `Data` (excluding `SteamLibrary`) | Pruned remotely via `osn-prune` |
| Local media array | Host-attached `/var/mnt/backup-array` | Jellyfin media library only (too large for offsite WAN transfer) | Local Restic `forget` / `prune` / `check` |
| OpenBao snapshots | Separate manual/CLI workflow | [OpenBao online Raft snapshots](../03-Services/01-Infrastructure/02-openbao.md#4-online-raft-snapshots) + offline recovery/unseal key material | Stored off-host outside Restic |

## What Is Excluded by Design

Paths that are regenerable, inconsistent when copied live, or disproportionate for WAN transfer are excluded intentionally (see [Repositories, Exclusions & Retention](../03-Services/01-Infrastructure/07-backup.md#repositories-exclusions--retention) for the full list):

- **Disposable caches (`CACHE_DIR`):** `/var/cache/containers` holds regenerable container caches on the boot SSD and is never backed up.
- **Live OpenBao Raft files (`infra/openbao/data`):** Copying live Raft storage files risks an inconsistent store; OpenBao state uses [online Raft snapshots](../03-Services/01-Infrastructure/02-openbao.md#4-online-raft-snapshots) instead.
- **Transient and re-downloadable share data:** `Temporary` is excluded from all shared `Data` backups, and `SteamLibrary` is excluded from offsite `osn` backups.

## Consistency & Alerting

Nightly jobs follow a [two-stage split](../03-Services/01-Infrastructure/07-backup.md#doco-cd-job-scheduling--two-stage-split): a `03:00` job briefly stops stateful containers and databases for clean snapshots, while a `04:00` zero-downtime job handles shared data, the Jellyfin media library, and pruning. Job failures trigger alerts through [Gotify](../03-Services/01-Infrastructure/08-gotify.md). See [`infra/backup`](../03-Services/01-Infrastructure/07-backup.md) for stack implementation details, credentials, and operational caveats.
