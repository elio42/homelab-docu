---
description: Scheduled Restic backup jobs orchestrated by Doco-CD across local, offsite SFTP, and dedicated media targets.
tags:
  - infrastructure
  - backups
  - restic
---

# Backups

:::note Draft Stack
`infra/backup` is still an unfinished draft undergoing redesign for the `ssd-container` / `hdd-storage` layout. See [Backups overview](../../05-Backups/01-backups.md) for the high-level backup strategy.
:::

The `infra/backup` stack runs scheduled [Restic](https://restic.net/) backup jobs natively through [Doco-CD](./01-doco-cd.md) using a custom Alpine-based container image (`ghcr.io/elio42/homelab-backup`). It splits nightly runs into a short container-downtime job (`backup-containers`) and a longer bulk-data and maintenance job (`backup-data`), replicating snapshots to a local Raspberry Pi (`pinas` over SFTP), an offsite Raspberry Pi (`osn` over SFTP via [WireGuard](./05-wireguard.md)), and a host-attached media backup array (`/var/mnt/backup-array`). Failures trigger priority-8 alerts through [Gotify](./08-gotify.md).

| | |
| --- | --- |
| **Stack** | [`infra/backup`](https://github.com/elio42/homelab/tree/main/infra/backup) · [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml) · [`image/`](https://github.com/elio42/homelab/tree/main/infra/backup/image) |
| **Upstream** | [restic/restic](https://github.com/restic/restic) ([docs](https://restic.readthedocs.io/)) · custom image [`build-backup.yaml`](https://github.com/elio42/homelab/blob/main/.github/workflows/build-backup.yaml) |
| **Access / Exposure** | Internal batch jobs only — no published ports, no external Docker networks, no reverse proxy route |
| **Dependencies** | [OpenBao](./02-openbao.md) (`depends_on: [openbao]` in [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/.doco-cd.yaml)); [Gotify](./08-gotify.md) (failure alerts); [WireGuard](./05-wireguard.md) (offsite `osn` reachability); host storage mounts |

## Configuration & Design Notes

### Doco-CD Job Scheduling & Two-Stage Split

Both services in [`infra/backup/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml) set `restart: "no"` and rely on Doco-CD's job scheduler (`cd.doco.job.enabled: "true"`, `execution_mode: "one_off"`, `skip_running: "true"`) so containers run only on schedule and overlapping runs are skipped.

| Service | Schedule | Timeout | `stop_services` | Script |
| --- | --- | --- | --- | --- |
| `backup-containers` | `0 3 * * *` | `1h30m` | 20 services (`timeout: 60s`) | [`backup-containers.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/backup-containers.sh) |
| `backup-data` | `0 4 * * *` | `6h` | None | [`backup-data.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/backup-data.sh) |

Splitting the workload into two jobs limits service downtime to the 03:00 container and Immich run. Bulk shared-data uploads, Jellyfin media backups, local pruning, and remote `osn-prune` maintenance run an hour later without pausing applications.

During `backup-containers`, Doco-CD stops these `<stack>/<service>` targets with a 60-second shutdown timeout before starting the job container and restarts them afterward:

- `immich`: `server`, `database`, `cache`
- `jellyfin`: `jellyfin`
- `upsnap`: `upsnap`
- `bittorrent`: `vpn`, `transmission`
- `media-management`: `vpn`, `seerr`, `prowlarr`, `sonarr`, `radarr`, `flaresolverr`
- `open-webui`: `open-webui`
- `synapse`: `synapse`
- [Authentik](./03-authentik.md): `database`, `server`, `worker`
- [Gotify](./08-gotify.md): `gotify`
- `homepage`: `homepage`

[Doco-CD](./01-doco-cd.md), [OpenBao](./02-openbao.md), [Nginx Proxy Manager](./04-npm.md), [Samba](./06-samba.md), [Home Assistant](../02-Applications/01-apps.md#home-assistant), `immich/machine-learning`, [Game Servers](../02-Applications/02-game-servers.md), and [Development](../02-Applications/03-development.md) stacks remain running.

### Repositories, Exclusions & Retention

Both containers set `hostname: homelab42` and `BACKUP_HOST: homelab42` so `restic backup --host homelab42` maintains a consistent snapshot host identity across ephemeral runs. A shared named volume (`restic-cache:/cache` via `RESTIC_CACHE_DIR: /cache`) persists Restic repository metadata between runs. Before invoking Restic, both scripts call `require_mountpoint /backup/data` to abort if the bind-mounted storage root is not an active mountpoint.

| Job | Source Path (Container) | Destination Repository | Exclusions | Retention / Maintenance |
| --- | --- | --- | --- | --- |
| `backup-containers` | `/backup/data/containers` | `sftp:pinas:/Data_Backup/Container_Backup` | `/backup/data/containers/infra/openbao/data` | Managed on `pinas` |
| `backup-containers` | `/backup/data/containers` | `sftp:osn:/Backups/Container_Backup` | `/backup/data/containers/infra/openbao/data` | Remote via `osn-prune` |
| `backup-containers` | `/backup/data/media/immich` | `sftp:pinas:/Data_Backup/Immich_Backup` | None | Managed on `pinas` |
| `backup-containers` | `/backup/data/media/immich` | `sftp:osn:/Backups/Immich_Backup` | None | Remote via `osn-prune` |
| `backup-data` | `/backup/data/shares/shared` | `sftp:pinas:/Data_Backup/Data_Backup` | `Temporary` | Managed on `pinas` |
| `backup-data` | `/backup/data/shares/shared` | `sftp:osn:/Backups/Data_Backup` | `Temporary`, `SteamLibrary`, `.recycle/SteamLibrary`, `.recycle/*/SteamLibrary` | Remote via `osn-prune` |
| `backup-data` | `/backup/data/media/jellyfin` | `/backup/jellyfin-repo` (`/var/mnt/backup-array`) | None | Local `forget`, `prune`, `check` |

OpenBao's live Raft directory (`infra/openbao/data`) is excluded from both container repositories because copying live Raft files can yield an inconsistent store; OpenBao state uses [online Raft snapshots](./02-openbao.md#4-online-raft-snapshots) instead. Offsite shared-data backups additionally exclude `SteamLibrary` and its `.recycle` paths to avoid pushing large re-downloadable game files over the WAN link. Disposable container caches live under `CACHE_DIR` (`/var/cache/containers`) per [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) and are never mounted into the backup containers.

The local Jellyfin repository runs `forget` (`--keep-daily 21 --keep-weekly 12 --keep-monthly 24 --keep-yearly 3`), `prune`, and `check` immediately after backing up `/backup/data/media/jellyfin`.

Offsite pruning is delegated to the remote host at the end of [`backup-data.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/backup-data.sh) over a separate SSH host alias (`osn-prune`) using its own SSH key (`id_osn_prune`):

```bash
RESTIC_REPOS="Container_Backup Immich_Backup Data_Backup"
RESTIC_PWDS="${REMOTE_CONTAINER_RESTIC_PWD} ${REMOTE_IMMICH_RESTIC_PWD} ${REMOTE_DATA_RESTIC_PWD}"

RESTIC_REPOS="${RESTIC_REPOS}" RESTIC_PWDS="${RESTIC_PWDS}" \
    ssh -o ServerAliveInterval=60 -o SendEnv=RESTIC_REPOS -o SendEnv=RESTIC_PWDS osn-prune
```

Delegating prune to `osn-prune` keeps append-only backup credentials (`osn`) separate from prune permissions (`osn-prune`) and runs `forget`/`prune`/`check` directly against local storage on the remote Pi instead of pulling pack data across WireGuard. `ServerAliveInterval=60` keeps the SSH connection alive during long prune runs.

### Ephemeral SSH Setup & Gotify Error Alerts

No SSH keys or client configs are stored on the host filesystem. Both services mount an in-memory `tmpfs` at `/root/.ssh:mode=0700`, and `setup_ssh()` in [`common.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/common.sh) base64-decodes the SSH secrets from environment variables at runtime:

- `/root/.ssh/id_pinas` (`0600`)
- `/root/.ssh/id_osn` (`0600`)
- `/root/.ssh/id_osn_prune` (`0600`, decoded when `SSH_KEY_OSN_PRUNE_B64` is set; required by `backup-data.sh`)
- `/root/.ssh/config` (`0600`), with a trailing `Host *` / `IdentitiesOnly yes` block appended so SSH only presents each alias's configured `IdentityFile`
- `/root/.ssh/known_hosts` (`0644`)

An `EXIT`/`INT`/`TERM` trap (`cleanup_runtime`) removes everything under `/root/.ssh/` when the script exits.

[`common.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/common.sh) enables `set -Eeuo pipefail` (plus `inherit_errexit`) and installs an `ERR` trap (`on_error`) that logs the script name, line number, failing command, and exit code, then posts a priority-8 alert once per run to `${GOTIFY_URL%/}/message` with `X-Gotify-Key: ${GOTIFY_TOKEN}` (`curl --max-time 15`). If `GOTIFY_URL` or `GOTIFY_TOKEN` is unset or Gotify is unreachable, `notify_gotify` logs a warning without masking the original non-zero exit status.

### Custom Image & Release Workflow

[`infra/backup/image/Dockerfile`](https://github.com/elio42/homelab/blob/main/infra/backup/image/Dockerfile) builds on Alpine, installs `bash`, `curl`, `openssh-client`, `restic`, and `tzdata`, and copies `common.sh`, `backup-containers.sh`, and `backup-data.sh` into `/usr/local/bin/`.

[`.github/workflows/build-backup.yaml`](https://github.com/elio42/homelab/blob/main/.github/workflows/build-backup.yaml) validates script syntax with `bash -n` on pull requests and publishes `ghcr.io/elio42/homelab-backup` on `backup-vX.Y.Z` tags (pushing `X.Y.Z` and `sha-<commit>`, with `latest` disabled) or via manual `workflow_dispatch`.

### SELinux & CI Mount Validation

Both services run with `security_opt: [label=disable]` and mount host directories without `:z` or `:Z` so backup containers can read files owned by other stacks without overwriting their private `:Z` or shared `:z` MCS labels. [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) forbids `:z`/`:Z` on top-level storage roots and explicitly allowlists `${CONTAINER_DIR:?}`, `${STORAGE_DIR:?}`, `/var/mnt/backup-array`, and `restic-cache` for `infra/backup`.

## Secrets

[`infra/backup/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/.doco-cd.yaml) declares `kv:secret:infra/backup` following the [KV v2 path convention](./02-openbao.md#kv-v2-path-convention). Every variable in `compose.yaml` fails closed if missing. No credential files are mounted from host disk; SSH keys, client config, and `known_hosts` are stored base64-encoded in OpenBao and decoded into `tmpfs` per run.

| OpenBao Path | Key | Used By | Purpose |
| --- | --- | --- | --- |
| `secret/infra/backup` | `CONTAINER_RESTIC_PWD` | `backup-containers` | Restic password for `pinas` container repository |
| `secret/infra/backup` | `IMMICH_RESTIC_PWD` | `backup-containers` | Restic password for `pinas` Immich repository |
| `secret/infra/backup` | `DATA_RESTIC_PWD` | `backup-data` | Restic password for `pinas` shared-data repository |
| `secret/infra/backup` | `REMOTE_CONTAINER_RESTIC_PWD` | Both | Restic password for `osn` container repository (backup and `osn-prune`) |
| `secret/infra/backup` | `REMOTE_IMMICH_RESTIC_PWD` | Both | Restic password for `osn` Immich repository (backup and `osn-prune`) |
| `secret/infra/backup` | `REMOTE_DATA_RESTIC_PWD` | `backup-data` | Restic password for `osn` shared-data repository (backup and `osn-prune`) |
| `secret/infra/backup` | `JELLY_RESTIC_PWD` | `backup-data` | Restic password for local `/backup/jellyfin-repo` |
| `secret/infra/backup` | `GOTIFY_URL` | Both | [Gotify](./08-gotify.md) base URL or `/message` endpoint |
| `secret/infra/backup` | `GOTIFY_TOKEN` | Both | Gotify application token sent in `X-Gotify-Key` |
| `secret/infra/backup` | `SSH_KEY_PINAS_B64` | Both | Base64-encoded private key written to `/root/.ssh/id_pinas` |
| `secret/infra/backup` | `SSH_KEY_OSN_B64` | Both | Base64-encoded private key written to `/root/.ssh/id_osn` |
| `secret/infra/backup` | `SSH_KEY_OSN_PRUNE_B64` | `backup-data` | Base64-encoded private key written to `/root/.ssh/id_osn_prune` |
| `secret/infra/backup` | `SSH_CONFIG_B64` | Both | Base64-encoded OpenSSH config defining `pinas`, `osn`, and `osn-prune` aliases |
| `secret/infra/backup` | `SSH_KNOWN_HOSTS_B64` | Both | Base64-encoded host keys written to `/root/.ssh/known_hosts` |

## Manual Setup & Operations

### 1. Publish the Custom Image

Tag a release matching `backup-vX.Y.Z` (or run the *Build Backup Image* workflow via `workflow_dispatch`) to publish `ghcr.io/elio42/homelab-backup:X.Y.Z`. Set the GHCR package visibility to **Public** once so Doco-CD pulls the image without registry credentials.

### 2. Prepare SSH Aliases, Keys & OpenBao Secrets

Create separate SSH keypairs for `pinas`, `osn`, and `osn-prune`, and define the three host aliases in an SSH config whose `IdentityFile` paths match the runtime paths decoded by `common.sh`:

```text
Host pinas
    HostName <pinas-host>
    User <user>
    IdentityFile /root/.ssh/id_pinas

Host osn
    HostName <osn-host>
    User <user>
    IdentityFile /root/.ssh/id_osn

Host osn-prune
    HostName <osn-host>
    User <prune-user>
    IdentityFile /root/.ssh/id_osn_prune
```

On the `osn` host, allow `AcceptEnv RESTIC_REPOS RESTIC_PWDS` in `sshd_config` for the prune account and restrict `id_osn_prune` in `authorized_keys` to the remote prune script. Base64-encode each private key, `config`, and `known_hosts` file (`base64 -w0 <file>`) and seed all 14 keys at `secret/infra/backup` in [OpenBao](./02-openbao.md).

### 3. Prepare Mounts & Initialize Restic Repositories

Mount the dedicated media backup array at `/var/mnt/backup-array` on the host (setting `chattr +i` on empty `/var/mnt/*` mount directories before mounting prevents writes from landing on the root filesystem when a disk is detached).

Before the first scheduled run, initialize each target Restic repository once with its matching password — for example, for the local Jellyfin repository:

```bash
sudo docker run --rm -it \
  --security-opt label=disable \
  -v /var/mnt/backup-array:/backup/jellyfin-repo \
  -e RESTIC_PASSWORD='<JELLY_RESTIC_PWD>' \
  ghcr.io/elio42/homelab-backup:1.0.0 \
  restic -r /backup/jellyfin-repo init
```

Initialize the `pinas` and `osn` SFTP repositories either directly on those hosts or through `restic -r sftp:<alias>:<path> init` using the corresponding SSH key and password.

### 4. Ad-Hoc Runs & Repository Inspection

Trigger or inspect a repository manually with a one-off container using the same image. For SFTP targets, pass the required `SSH_*_B64` variables and source `/usr/local/bin/common.sh` before calling `setup_ssh` and `restic`:

```bash
sudo docker run --rm \
  --security-opt label=disable \
  --tmpfs /root/.ssh:mode=0700 \
  -v /var/mnt/backup-array:/backup/jellyfin-repo:ro \
  -e RESTIC_PASSWORD='<JELLY_RESTIC_PWD>' \
  ghcr.io/elio42/homelab-backup:1.0.0 \
  restic -r /backup/jellyfin-repo snapshots
```

## Quirks & Caveats

- [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml) currently mounts only `${STORAGE_DIR:?}:/backup/data:ro` (marked with a `TODO` for the `ssd-container` / `hdd-storage` split), and both scripts still read `/backup/data/containers`, `/backup/data/media/immich`, `/backup/data/shares/shared`, and `/backup/data/media/jellyfin` rather than `${CONTAINER_DIR}` (`/var/mnt/ssd-container`) and the `${STORAGE_DIR}/Data`, `${STORAGE_DIR}/Immich`, and `${STORAGE_DIR}/Jellyfin_Media` layout in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env). `backup-data` also carries a bare-metal `TODO` for mounting `/var/mnt/backup-array`.
- `gotify/gotify` is listed in `cd.doco.job.stop_services` so its SQLite database is paused cleanly at 03:00. If `backup-containers.sh` fails during that window, `notify_gotify` cannot reach [Gotify](./08-gotify.md) and logs a warning instead; check container or Doco-CD logs for failures in that job. `backup-data` (04:00) does not stop Gotify and delivers alerts normally.
- Excluding `/backup/data/containers/infra/openbao/data` and keeping `openbao` out of `stop_services` means nightly Restic jobs do not back up OpenBao secrets. Capture OpenBao state separately with [online Raft snapshots](./02-openbao.md#4-online-raft-snapshots).
- Adding a stateful stack or renaming a Compose service key requires updating `cd.doco.job.stop_services` in `infra/backup/compose.yaml`. `home-assistant`, [Nginx Proxy Manager](./04-npm.md#quirks--caveats), [Samba](./06-samba.md), `immich/machine-learning`, `game-servers/*`, and `dev/*` are currently not stopped during backups.
- Both scripts call `require_mountpoint /backup/data`, but `backup-data.sh` does not check `require_mountpoint /backup/jellyfin-repo`, and [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) only binds `docker.service` to `/var/mnt/ssd-container`. Rely on `chattr +i` on `/var/mnt/backup-array` when unmounted so writes cannot spill onto the root filesystem.
- `backup-data.sh` prunes the local Jellyfin repo and triggers remote maintenance on `osn-prune`, but leaves retention and pruning for all three `pinas` repositories to the `pinas` host.
- Because `common.sh` uses `set -Eeuo pipefail`, an error on an early repository (for example an unreachable `pinas` target) aborts the script before downstream targets (`osn`, Jellyfin local backup, or `osn-prune`) run.
- `backup-data.sh` sends `RESTIC_PWDS` to `osn-prune` as a single space-separated environment variable; whitespace inside `REMOTE_CONTAINER_RESTIC_PWD`, `REMOTE_IMMICH_RESTIC_PWD`, or `REMOTE_DATA_RESTIC_PWD` will break argument splitting on the remote host.
