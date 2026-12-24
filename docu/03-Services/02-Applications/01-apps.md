---
description: Application stacks deployed under apps/ for media, photos, home automation, chat, LLM access, and LAN utilities.
tags:
  - applications
  - services
  - docker-compose
---

# Applications

The `apps/` directory holds all user-facing application stacks deployed on the homelab host. [Doco-CD](../01-Infrastructure/01-doco-cd.md) auto-discovers every directory under `apps/` (`depth: 1`, `delete: true`, `remove_volumes: true`) from the root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml), enforces `depends_on: [npm]`, and injects [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) (`CONTAINER_DIR`, `STORAGE_DIR`, `CACHE_DIR`, `APP_UID`/`APP_GID` = `2000`, `TZ` = `Europe/Zurich`). Proxied stacks publish no host ports; only their HTTP-facing container joins a dedicated per-stack network owned by [Nginx Proxy Manager](../01-Infrastructure/04-npm.md#per-stack-network-architecture) (`external: true`), addressed in NPM by host-unique `container_name`. `home-assistant` (with `esphome`) and `upsnap` use `network_mode: host` instead.

Persistent container state lives on SSD under `${CONTAINER_DIR}/apps/<stack>/<volume>` with private SELinux relabeling (`:Z`), disposable caches sit on the boot SSD under `${CACHE_DIR}/apps/<stack>/<volume>` (never backed up), and bulk HDD paths under `${STORAGE_DIR}` are allowlisted in [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) with `:z` when shared across stacks (see [Architecture](../../01-Overview/01-architecture.md) for the shared storage, naming, UID, and SELinux conventions). During the nightly `03:00` `backup-containers` job, Doco-CD stops all application containers except `home-assistant`, `home-assistant-esphome`, and `immich-machine-learning` (see [Backups](../01-Infrastructure/07-backup.md#doco-cd-job-scheduling--two-stage-split)). Stacks with secrets pull them from [OpenBao](../01-Infrastructure/02-openbao.md#kv-v2-path-convention) at `secret/apps/<stack>`, and `:0.0.0` placeholder tags are replaced with digest-pinned releases via [Renovate](../../04-Updates/01-updates.md).

| Stack | NPM Target / Mode | HDD / Host Mounts | OpenBao Path | Stopped at `03:00` |
| --- | --- | --- | --- | --- |
| [Immich](#immich) | `immich-server:2283` | `STORAGE_DIR/Immich` | `secret/apps/immich` | All except `machine-learning` |
| [Jellyfin](#jellyfin) | `jellyfin:8096` | `STORAGE_DIR/Jellyfin_Media` | — | Yes |
| [Media Management](#media-management) | `media-management-vpn:<port>` | `STORAGE_DIR/Jellyfin_Media` | `secret/apps/media-management` | Yes (all 6) |
| [BitTorrent](#bittorrent) | `bittorrent-vpn:9091` | `STORAGE_DIR/Jellyfin_Media` | `secret/apps/bittorrent` | Yes (both) |
| [Home Assistant](#home-assistant) | `network_mode: host` | — | — | No |
| [Open WebUI](#open-webui) | `open-webui:8080` | — | `secret/apps/open-webui` | Yes |
| [Synapse](#synapse) | `synapse:8008` | — | — | Yes |
| [Homepage](#homepage) | `homepage:3000` | `STORAGE_DIR/homepage:ro` | — | Yes |
| [UpSnap](#upsnap) | `network_mode: host` | — | — | Yes |

## Immich

- **Stack**: [`apps/immich`](https://github.com/elio42/homelab/tree/main/apps/immich) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/immich/compose.yaml), [`immich.env`](https://github.com/elio42/homelab/blob/main/apps/immich/immich.env), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/immich/.doco-cd.yaml))
- **Upstream**: [immich-app/immich](https://github.com/immich-app/immich) ([docs](https://immich.app/docs))

Self-hosted photo and video library handling mobile backups, indexing, and face/object search. The stack runs four containers: `immich-server`, `immich-machine-learning`, `immich-cache` (Valkey 9), and `immich-database` (`ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0` with `shm_size: 128mb` and `--data-checksums`). Only `immich-server` joins the external `immich` NPM network alongside Compose's private `default` network, keeping the database, cache, and ML service unreachable from NPM.

Storage is split across all three host tiers directly in `compose.yaml` rather than using upstream's `UPLOAD_LOCATION` and `DB_DATA_LOCATION` variables: uploads live on the HDD at `${STORAGE_DIR}/Immich:/data:Z`, Postgres data stays on the container SSD at `${CONTAINER_DIR}/apps/immich/db-data:/var/lib/postgresql/data:Z` (`DB_STORAGE_TYPE: 'HDD'` stays commented out), and the ML model cache sits on the boot SSD at `${CACHE_DIR}/apps/immich/model-cache:/cache:Z` so downloaded models are excluded from backups and fetched on demand. Both `hwaccel.transcoding.yml` and `hwaccel.ml.yml` remain commented out (CPU-only transcoding and inference), and `MACHINE_LEARNING_MODEL_REVISION: v2` is left commented out for a later upgrade.

Because a nested `env_files` list in Doco-CD replaces the inherited category list rather than appending to it, [`apps/immich/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/immich/.doco-cd.yaml) explicitly reloads `homelab.env` before `immich.env`:

```yaml
env_files:
  - ../../homelab.env
  - immich.env
```

`immich.env` sets `DB_USERNAME=postgres`, `DB_DATABASE_NAME=immich`, and `REDIS_HOSTNAME=cache` to match the repository's [service naming convention](../../01-Overview/01-architecture.md#naming) (upstream calls this service `redis`; the ML URL keeps upstream's default `http://immich-machine-learning:3003`, which resolves via `container_name`). `immich-server` and `immich-machine-learning` are pinned directly in `compose.yaml` instead of using `IMMICH_VERSION` so Renovate can track them; [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) groups both images into one `immich` PR with `automerge: false` so they never drift apart, and also disables automerge on `ghcr.io/immich-app/postgres` because database image updates are release-coupled.

During nightly `03:00` backups, `immich/server`, `immich/database`, and `immich/cache` stop while `immich/machine-learning` stays running, as it holds no persistent state outside the disposable model cache.

- **Secrets**: `secret/apps/immich` — `DB_PASSWORD`

## Jellyfin

- **Stack**: [`apps/jellyfin`](https://github.com/elio42/homelab/tree/main/apps/jellyfin) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/jellyfin/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/jellyfin/.doco-cd.yaml))
- **Upstream**: [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin) ([docs](https://jellyfin.org/docs/))

Media server streaming the homelab's movie and TV library through NPM (`jellyfin:8096`). Running fully behind NPM disables local LAN/DLNA auto-discovery, which is an accepted trade-off (clients connect via the HTTPS URL instead). The container runs non-root as `${APP_UID}:${APP_GID}` (`2000:2000`) on a digest-pinned release; because the image does not self-chown mounted volumes, its SSD directories and `Jellyfin_Media` must be pre-created as `2000:2000` (see [Bootstrapping](../../01-Overview/03-bootstrapping.md#2-mount-storage--pre-create-non-root-directories)).

Config (`/config:Z`) and transcode/metadata cache (`/cache:Z`) are both mounted under `${CONTAINER_DIR}/apps/jellyfin/` on the container SSD (not `CACHE_DIR`), while media comes from `${STORAGE_DIR}/Jellyfin_Media:/media:z`. The shared `:z` SELinux label is required because `bittorrent`, `media-management`, and [`dev/jellyfin-dev`](./03-development.md#jellyfin-dev) mount the same HDD directory. No GPU or `/dev/dri` device passthrough is configured in `compose.yaml`, so transcoding runs on CPU unless hardware devices are added later.

Nightly `03:00` `backup-containers` stops Jellyfin to snapshot its SSD state; the media library itself is backed up separately at `04:00` by `backup-data` to `/var/mnt/backup-array` without stopping the container (see [Backups](../01-Infrastructure/07-backup.md#repositories-exclusions--retention)).

## Media Management

- **Stack**: [`apps/media-management`](https://github.com/elio42/homelab/tree/main/apps/media-management) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/media-management/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/media-management/.doco-cd.yaml))
- **Upstream**: [Gluetun](https://github.com/qdm12/gluetun), [Seerr](https://github.com/seerr-team/seerr), [Prowlarr](https://github.com/Prowlarr/Prowlarr), [Sonarr](https://github.com/Sonarr/Sonarr), [Radarr](https://github.com/Radarr/Radarr), [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr)

Automated media request, indexer, and library management stack routing all outbound tracker and metadata traffic through a ProtonVPN WireGuard sidecar.

`vpn` (`media-management-vpn`, `qmcgaw/gluetun`) runs with `NET_ADMIN`, `/dev/net/tun`, and `SERVER_COUNTRIES=Switzerland`, and is the only container attached to the external `media-management` NPM network. All five application containers (`seerr`, `prowlarr`, `flaresolverr`, `sonarr`, `radarr`) set `network_mode: "service:vpn"` and wait on `vpn` passing its healthcheck. Because they share one network namespace, inter-service communication uses `localhost` (Prowlarr to FlareSolverr on `8191`, Prowlarr and Seerr to Sonarr on `8989` and Radarr on `7878`), and NPM proxy hosts target `media-management-vpn` on each app's port (`5055` Seerr, `9696` Prowlarr, `8989` Sonarr, `7878` Radarr).

Gluetun sets `FIREWALL_OUTBOUND_SUBNETS=192.168.0.0/24` for LAN access. Unlike `bittorrent`, `apps/media-management/compose.yaml` does not currently include `172.16.0.0/12` or `FIREWALL_INPUT_PORTS` for the UI ports.

:::note TODO
Verify on the host whether NPM can reach the `media-management` UIs over the Docker bridge subnet, or whether `172.16.0.0/12` and `FIREWALL_INPUT_PORTS` (`5055,9696,8989,7878`) need to be added to `vpn` as in `bittorrent`.
:::

Per-service details:

- `seerr` runs hardened with `init: true`, `no-new-privileges`, `cap_drop: [ALL]`, `LOG_LEVEL=debug`, and an HTTP healthcheck against `http://localhost:5055/api/v1/settings/public`.
- `flaresolverr` carries no persistent volume, using an in-memory `tmpfs` at `/tmp:size=256M,mode=1777` for headless browser state.
- `prowlarr`, `sonarr`, and `radarr` use LinuxServer.io images with `PUID`/`PGID` = `2000`. Both `sonarr` and `radarr` mount `${STORAGE_DIR}/Jellyfin_Media:/data:z` — the exact same `/data` container path used by `bittorrent/transmission` so imports use hardlinks and atomic moves on the HDD instead of copying.

- **Secrets**: `secret/apps/media-management` — `WIREGUARD_PRIVATE_KEY`
- **Manual setup**: Connect Prowlarr to FlareSolverr (`http://localhost:8191`) and to Sonarr/Radarr over `localhost`, configure Transmission as the download client in Sonarr/Radarr, and link Seerr to Jellyfin, Sonarr, and Radarr.

## BitTorrent

- **Stack**: [`apps/bittorrent`](https://github.com/elio42/homelab/tree/main/apps/bittorrent) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/bittorrent/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/bittorrent/.doco-cd.yaml))
- **Upstream**: [Gluetun](https://github.com/qdm12/gluetun), [Transmission](https://transmissionbt.com/) ([LinuxServer.io image](https://docs.linuxserver.io/images/docker-transmission/))

Dedicated Transmission download client isolated behind its own ProtonVPN WireGuard Gluetun tunnel with automatic NAT-PMP port forwarding. Separating its tunnel from `media-management` keeps `PORT_FORWARD_ONLY=on` server selection scoped strictly to torrent traffic.

```yaml
- PORT_FORWARD_ONLY=on
- VPN_PORT_FORWARDING=on
- VPN_PORT_FORWARDING_PROVIDER=protonvpn
- VPN_PORT_FORWARDING_UP_COMMAND=/bin/sh /gluetun/update-transmission.sh {{PORT}}
# Allow npm (docker bridge subnets) and the LAN to reach the proxied UI.
- FIREWALL_OUTBOUND_SUBNETS=192.168.0.0/24,172.16.0.0/12
- FIREWALL_INPUT_PORTS=9091
```

Whenever ProtonVPN assigns or rotates a forwarded peer port, Gluetun executes `/gluetun/update-transmission.sh {{PORT}}` to update Transmission's listening port. Allowing both `192.168.0.0/24` and `172.16.0.0/12` outbound alongside `FIREWALL_INPUT_PORTS=9091` lets NPM reach the Web UI and RPC endpoint at `bittorrent-vpn:9091` over the `bittorrent` Docker bridge network.

`transmission` (`bittorrent-transmission`) shares `vpn`'s network namespace (`network_mode: "service:vpn"`, waiting on `vpn: service_healthy`), runs as `PUID`/`PGID` = `2000`, and raises `ulimits.nofile` to `65536` for concurrent peer sockets. Its SSD volumes hold `/config:Z` and `/watch:Z`, while `${STORAGE_DIR}/Jellyfin_Media:/data:z` matches the `/data` path in Sonarr and Radarr for hardlink-safe imports.

- **Secrets**: `secret/apps/bittorrent` — `WIREGUARD_PRIVATE_KEY`
- **Manual setup**: Place the executable `update-transmission.sh` hook script at `${CONTAINER_DIR}/apps/bittorrent/vpn/update-transmission.sh` (outside Git) so Gluetun can push forwarded port changes to Transmission RPC.

## Home Assistant

- **Stack**: [`apps/home-assistant`](https://github.com/elio42/homelab/tree/main/apps/home-assistant) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/home-assistant/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/home-assistant/.doco-cd.yaml))
- **Upstream**: [Home Assistant](https://www.home-assistant.io/) ([docs](https://www.home-assistant.io/docs/)), [ESPHome](https://esphome.io/)

Home automation controller paired with ESPHome for local IoT device management and OTA firmware updates.

Both `home-assistant` and `home-assistant-esphome` run with `network_mode: host` instead of joining an NPM bridge network, as mDNS, SSDP, Zeroconf, and ESPHome node/OTA discovery require direct LAN multicast access. Neither container runs `privileged`, and no USB coordinator devices are passed through in `compose.yaml` (initial ESPHome flashing uses Web Serial in the browser, and ESPHome runs without built-in login on the LAN). `home-assistant` mounts `/etc/localtime:/etc/localtime:ro`, and `${CONTAINER_DIR}/apps/home-assistant/config:/config:Z`, with `stop_grace_period: 60s` so SQLite flushes cleanly on shutdown. `esphome` mounts `${CONTAINER_DIR}/apps/home-assistant/esphome:/config:Z` and `/etc/localtime:ro`.

- **Host Bluetooth / D-Bus (disabled)**: `home-assistant` does not mount `/run/dbus`, so the host's Bluetooth adapter is not available to it and Home Assistant logs a Bluetooth permission error at startup. A plain `/run/dbus:/run/dbus:ro` mount does not work on uCore: SELinux denies `container_t` write access to `/run/dbus/system_bus_socket` (seen on the VM test, 2026-12-15), and the socket must not be relabelled. To enable Bluetooth later, pick one before adding the mount back: `security_opt: [label=disable]` for `home-assistant` (it already runs on host networking, so this mainly drops file confinement; `architecture.md` currently limits `label=disable` to three stacks), or a small local SELinux policy module allowing `container_t` to talk to `system_dbusd_t`. `/run/dbus` is still allowlisted in `validate-storage.py`.

Both containers are intentionally omitted from `backup-containers`'s `stop_services` list so automations stay online during the `03:00` backup window.

- **Manual setup**: Because both containers use host networking, NPM proxy hosts must target the host LAN interface (`<host>:8123` for Home Assistant with WebSockets enabled, `<host>:6052` for ESPHome) rather than a container name, and `configuration.yaml` needs `http.trusted_proxies` configured for the NPM address.

## Open WebUI

- **Stack**: [`apps/open-webui`](https://github.com/elio42/homelab/tree/main/apps/open-webui) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/open-webui/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/open-webui/.doco-cd.yaml))
- **Upstream**: [open-webui/open-webui](https://github.com/open-webui/open-webui) ([docs](https://docs.openwebui.com/))

Chat frontend for local LLMs backed by an external Ollama host on the LAN (`OLLAMA_BASE_URL=http://192.168.0.100:11434`). The homelab server itself runs no Ollama container and passes through no GPU; `ENABLE_RAG_LOCAL_MODELS=False` and `ENABLE_LOCAL_WHISPER=False` keep Open WebUI from pulling local embedding or speech models onto the server.

State is stored on SSD at `${CONTAINER_DIR}/apps/open-webui/data:/app/backend/data:Z`. The container joins the external `open-webui` NPM network (proxy target `open-webui:8080`, WebSockets enabled).

- **Secrets**: `secret/apps/open-webui` — `WEBUI_SECRET_KEY`

## Synapse

- **Stack**: [`apps/synapse`](https://github.com/elio42/homelab/tree/main/apps/synapse) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/synapse/compose.yaml))
- **Upstream**: [element-hq/synapse](https://github.com/element-hq/synapse) ([docs](https://element-hq.github.io/synapse/latest/))

Single-container Matrix homeserver (`matrixdotorg/synapse`) running as `UID`/`GID` = `2000` on the external `synapse` NPM network (`synapse:8008`).

Synapse intentionally uses its built-in SQLite database rather than a companion PostgreSQL container, which is sufficient at this deployment's scale. Configuration (`SYNAPSE_CONFIG_PATH=/data/homeserver.yaml`), signing keys, media store, and the SQLite database all live in `${CONTAINER_DIR}/apps/synapse/data:/data:Z` (pre-created as `2000:2000` during [Bootstrapping](../../01-Overview/03-bootstrapping.md#2-mount-storage--pre-create-non-root-directories)). The stack has no `.doco-cd.yaml` and pulls no OpenBao secrets—Synapse's secrets reside directly in `homeserver.yaml` and the signing key file on the container SSD.

- **Manual setup**: Generate the initial `homeserver.yaml` and signing key into `${CONTAINER_DIR}/apps/synapse/data` using Synapse's `generate` command before first startup, and configure NPM routing (plus `.well-known/matrix/*` responses if federation or client auto-discovery is enabled).

## Homepage

- **Stack**: [`apps/homepage`](https://github.com/elio42/homelab/tree/main/apps/homepage) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/homepage/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/homepage/.doco-cd.yaml))
- **Upstream**: [gethomepage/homepage](https://github.com/gethomepage/homepage) ([docs](https://gethomepage.dev/))

Dashboard startpage (digest-pinned, `PUID`/`PGID` = `2000`) proxied at `homepage:3000`. Dashboard YAML definitions (`services.yaml`, `widgets.yaml`, `bookmarks.yaml`, `settings.yaml`) and widget API keys live outside Git on the container SSD at `${CONTAINER_DIR}/apps/homepage/config:/app/config:Z`, with custom icons at `${CONTAINER_DIR}/apps/homepage/icons:/app/public/images:Z`.

A dedicated HDD directory is mounted read-only at `${STORAGE_DIR}/homepage:/mnt/hdd_drive:ro,Z` (allowlisted in `validate-storage.py`) solely so Homepage's resources widget can report HDD filesystem fill level without accessing media or share data. No Docker socket is mounted.

- **Manual setup**: Uncomment and set `HOMEPAGE_ALLOWED_HOSTS` in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) to match the NPM proxy hostname before deploying; `compose.yaml` fails closed if it is unset.

## UpSnap

- **Stack**: [`apps/upsnap`](https://github.com/elio42/homelab/tree/main/apps/upsnap) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/apps/upsnap/compose.yaml), [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/apps/upsnap/.doco-cd.yaml))
- **Upstream**: [seriousm4x/UpSnap](https://github.com/seriousm4x/UpSnap)

Wake-on-LAN web utility (digest-pinned) for waking and polling LAN hosts across `UPSNAP_SCAN_RANGE=192.168.0.0/24`, with PocketBase state persisted at `${CONTAINER_DIR}/apps/upsnap/data:/app/pb_data:Z`.

```yaml
cap_drop:
  - ALL
cap_add:
  - NET_RAW # Needed for ICMP & nmap
network_mode: host # host is required for WOL magic packets
```

Host networking is required to broadcast Layer 2 Wake-on-LAN magic packets, while dropping all capabilities except `NET_RAW` limits container privileges to the ICMP ping and `nmap` discovery checks UpSnap needs. Non-root execution, FQDNs, and custom DNS can also be configured later via upstream options.

- **Manual setup**: Because UpSnap uses `network_mode: host`, proxy it through NPM via the host interface (`<host>:8090`) rather than a Docker container name, and put it behind [Authentik](../01-Infrastructure/03-authentik.md#manual-setup--click-ops) forward auth or LAN-only access if exposed on `*.homelab.shadedtoucan.ch`.
