---
description: Containerized SMB file server exposing the HDD Data share and SSD container-state tree over LAN and VPN.
tags:
  - infrastructure
  - storage
  - smb
---

# Samba

[Samba](https://www.samba.org/) (deployed via [`ServerContainers/samba`](https://github.com/ServerContainers/samba)) provides authenticated SMB file sharing over LAN and WireGuard VPN on host TCP port `445`. It exposes two shares: the general-purpose HDD `Data` directory for everyday files and the SSD `Containers` tree for direct file-level access to persistent container volumes. [Doco-CD](./01-doco-cd.md) deploys the stack after [OpenBao](./02-openbao.md) and injects the SMB account password at deploy time.

| | |
| --- | --- |
| **Stack** | [`infra/samba`](https://github.com/elio42/homelab/tree/main/infra/samba) · [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/samba/compose.yaml) |
| **Upstream** | [ServerContainers/samba](https://github.com/ServerContainers/samba) ([Samba](https://www.samba.org/)) |
| **Access / Exposure** | Host TCP port `445` (`445:445`) over LAN and WireGuard VPN; no reverse proxy route |
| **Dependencies** | [OpenBao](./02-openbao.md) (`depends_on: [openbao]` in `.doco-cd.yaml`); host SSD (`CONTAINER_DIR`) and HDD (`STORAGE_DIR`) mounts |

## Configuration & Design Notes

### Shares & Volume Layout

[`infra/samba/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/samba/compose.yaml) defines two browseable, read-write shares, both restricted to the `elio` account with `guest ok = no`:

| Share | Host Path | Container Path | Ownership & Mode | Recycle Bin |
| --- | --- | --- | --- | --- |
| `Data` | `${STORAGE_DIR}/Data` (`/var/mnt/hdd-storage/Data`) | `/shares/data` | `elio` (UID `1000`), `map archive = no` | `.recycle` (`keeptree`, `versions`) |
| `Containers` | `${CONTAINER_DIR}` (`/var/mnt/ssd-container`) | `/shares/containers` | `force user = root`, `inherit owner = yes`, `0666` / `0777` | Disabled |

`Data` maps the HDD directory reserved for Samba and backups in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env). Setting `map archive = no` prevents Samba from toggling the POSIX owner execute bit to store the DOS archive attribute. Enabling `vfs objects = recycle` moves deleted files into `.recycle` at the share root while preserving subdirectories (`recycle:keeptree = yes`) and keeping multiple versions of identically named deleted files (`recycle:versions = yes`).

`Containers` exposes the entire SSD container-state tree without a recycle bin so config files and game-server data can be inspected or edited over SMB. Because stacks write under mixed UIDs (root, the shared `apps` identity `2000:2000`, and image-specific service users), the share overrides user and permission mapping:

```ini
force user = root
inherit owner = yes
create mask = 0666
force create mode = 0666
directory mask = 0777
force directory mode = 0777
```

Forcing `root` lets SMB clients read and modify files across every stack regardless of container UID. `inherit owner = yes` preserves the parent directory's UID on newly created files instead of reassigning them to `root`, while forcing `0666`/`0777` modes keeps those files accessible to non-root containers.

### Image Variant, Flags & Account Mapping

The stack runs the digest-pinned `smbd-only-latest` tag of `ghcr.io/servercontainers/samba`. This variant runs only `smbd` on TCP `445` without NetBIOS (`nmbd`), Avahi/mDNS, or WS-Discovery (`wsdd`), keeping the container surface minimal and relying on direct IP or hostname connections instead of LAN broadcast discovery. Renovate updates the pinned SHA256 digest automatically after its soak period.

Two entrypoint flags tighten runtime behavior: `FAIL_FAST: 1` aborts startup if user or group creation hits a conflict or error, and `DISABLE_FRUIT_DEFAULTS: 1` turns off the image's default `vfs_fruit` macOS extensions so share VFS stacks stay explicit.

Unlike non-root application stacks that adopt `APP_UID`/`APP_GID` (`2000:2000`) from `homelab.env`, Samba sets `UID_elio: 1000` so files written to `[Data]` carry UID `1000` on the HDD.

### SELinux, Networking & Backups

`compose.yaml` sets `security_opt: [label=disable]` and mounts both host paths without `:z` or `:Z`. Relabeling `${CONTAINER_DIR}` would strip or overwrite the private `:Z` and shared `:z` MCS labels owned by every other container on the host. [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) rejects `:z`/`:Z` on top-level storage roots and explicitly allowlists `${STORAGE_DIR:?}/Data` and `${CONTAINER_DIR:?}` for `infra/samba`.

Because SMB is a non-HTTP protocol, the stack joins no external Docker networks and publishes `445:445` directly on the host rather than sitting behind [Nginx Proxy Manager](./04-npm.md).

Nightly `backup-containers` jobs in [Backups](./07-backup.md#doco-cd-job-scheduling--two-stage-split) do not list `samba` in `cd.doco.job.stop_services`, so SMB shares remain available during the 03:00 container backup run.

## Secrets

[`infra/samba/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/samba/.doco-cd.yaml) depends on `openbao` and maps `kv:secret:infra/samba` following the [KV v2 path convention](./02-openbao.md#kv-v2-path-convention). `compose.yaml` fails closed if the key is absent.

| OpenBao Path | Key | Container Variable | Purpose |
| --- | --- | --- | --- |
| `secret/infra/samba` | `SAMBA_PASS` | `ACCOUNT_elio` | Password for the `elio` SMB account |

## Quirks & Caveats

- `[Containers]` intentionally exposes the full `${CONTAINER_DIR}` tree with `force user = root` and `label=disable`. Although `infra/openbao/data` sits inside that tree, OpenBao's Raft storage is encrypted at rest and useless without the TPM-sealed unseal key. The practical risk is corrupting live databases or modifying container configs, so treat `SAMBA_PASS` as privileged access to container state and avoid editing live databases during the 03:00 backup window.
- Samba does not automatically purge `.recycle` on the `[Data]` share; deleted files remain on disk until removed manually.
- Because `smbd-only-latest` omits NetBIOS, Avahi, and WS-Discovery, the host does not appear in automatic Windows Network or macOS Finder discovery. Connect directly via `//<host>/Data` and `//<host>/Containers`.
- `UID_elio` is set to `1000` instead of `APP_UID` (`2000`), so `${STORAGE_DIR}/Data` must stay owned by UID `1000` for `elio` to write files.
- Host provisioning in [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) binds `docker.service` to `var-mnt-ssd\x2dcontainer.mount` but not to `/var/mnt/hdd-storage`. If the HDD is unmounted when `samba` starts, Docker bind-mounts an empty `/var/mnt/hdd-storage/Data` directory on the root filesystem instead of the drive.
