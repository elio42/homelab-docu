---
description: Containerized multiplayer game servers under game-servers/, covering ports, storage layout, Wine/Proton settings, and OpenBao secrets.
tags:
  - applications
  - game-servers
  - docker
---

# Game Servers

All stacks under [`game-servers/`](https://github.com/elio42/homelab/tree/main/game-servers) are auto-discovered (`depth: 1`, `delete: true`, `remove_volumes: true`) by [Doco-CD](../01-Infrastructure/01-doco-cd.md) via the root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) and inherit [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env). The category declares `depends_on: [npm]` even though none of these servers route through [Nginx Proxy Manager](../01-Infrastructure/04-npm.md#quirks--caveats) or serve under `*.homelab.shadedtoucan.ch`; instead, each stack publishes raw TCP/UDP game ports directly on the host. Because `npm` depends on [OpenBao](../01-Infrastructure/02-openbao.md), OpenBao is ready before `game-servers` deploys, though an NPM deploy failure holds this category as well.

Saves, configs, and mods live on the container SSD under `${CONTAINER_DIR:?}/game-servers/<stack>/<volume>` (`/var/mnt/ssd-container/game-servers/...`), enforced by [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py). Every bind mount uses private SELinux relabeling (`:Z`). Because the [Samba](../01-Infrastructure/06-samba.md) `Containers` share exposes `${CONTAINER_DIR}`, world saves, mods, and INI files can be edited directly over SMB. Stacks pinned to `0.0.0` placeholder tags (`ark-ascended`, `minecraft-og`, `satisfactory`) rely on [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) to replace `0.0.0` with a digest-pinned release on `main` before deployment.

All four active stacks set `restart: unless-stopped` with no Compose `profiles` or `deploy.replicas: 0` gating, so they run continuously once deployed (`minecraft-ready` is currently an empty `.gitkeep` slot). To take an active server offline while keeping its Compose file and world saves intact, use the Doco-CD hibernation workflow in [Stack Lifecycle & Hibernation](../../01-Overview/01-architecture.md#stack-lifecycle--hibernation). None of `game-servers/*` are listed in `cd.doco.job.stop_services` in [`infra/backup/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml) ([Backups](../01-Infrastructure/07-backup.md#doco-cd-job-scheduling--two-stage-split)), so running servers are not paused during the 03:00 `backup-containers` job and are snapshotted live once the pending `CONTAINER_DIR` / `STORAGE_DIR` backup overhaul lands (currently `infra/backup` mounts only `${STORAGE_DIR}`).

| Stack | Host Ports | Status / Restart Policy | OpenBao Secrets |
| --- | --- | --- | --- |
| [`ark-ascended`](https://github.com/elio42/homelab/tree/main/game-servers/ark-ascended) | `7878/udp`, `27020/tcp` (RCON) | `unless-stopped` | `secret/game-servers/ark-ascended` |
| [`minecraft-og`](https://github.com/elio42/homelab/tree/main/game-servers/minecraft-og) | `25585/tcp` | `unless-stopped` | None |
| [`minecraft-ready`](https://github.com/elio42/homelab/tree/main/game-servers/minecraft-ready) | — | Inactive (`.gitkeep` only) | None |
| [`satisfactory`](https://github.com/elio42/homelab/tree/main/game-servers/satisfactory) | `7777/tcp`, `7777/udp`, `8888/tcp` | `unless-stopped` | None |
| [`space-engineers`](https://github.com/elio42/homelab/tree/main/game-servers/space-engineers) | `27016/udp` (`mode: host`) | `unless-stopped` | `secret/game-servers/space-engineers` |

## ARK: Survival Ascended

**Stack:** [`game-servers/ark-ascended`](https://github.com/elio42/homelab/tree/main/game-servers/ark-ascended) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/ark-ascended/compose.yaml) · [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/ark-ascended/.doco-cd.yaml)) · **Upstream:** [`jsknnr/ark-ascended-server`](https://github.com/jsknnr/ark-ascended-server) (`sknnr/ark-ascended-server`)

Runs the Windows ARK: Survival Ascended dedicated server via Proton/Wine using `sknnr/ark-ascended-server:0.0.0`, hosting `TheIsland_WP` under session name `Ark Ascended Containerized`. BattlEye is disabled via `EXTRA_FLAGS=-NoBattlEye`, and three CurseForge mods (`MODS=928708,932917,1074189`) are loaded at startup. Persistent saves and INI configs mount at `${CONTAINER_DIR:?}/game-servers/ark-ascended/saved:/home/steam/ark/ShooterGame/Saved:Z`. The container runs under its built-in `steam` user (fixed UID `10000`) rather than `APP_UID`/`APP_GID`; if Docker auto-creates the host bind-mount folder as `root:root 0755`, the server cannot write to it unless ownership matches UID `10000`.

Inside the container, the server listens on `GAME_PORT=7777` and `RCON_PORT=27020`, but `compose.yaml` remaps game traffic to host port `7878/udp` (`7878:7777/udp`) because `satisfactory` already claims `7777/udp`. RCON is published directly on `27020:27020/tcp` and should stay restricted to LAN/VPN at the firewall.

[`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/ark-ascended/.doco-cd.yaml) fetches `kv:secret:game-servers/ark-ascended` following the [OpenBao KV v2 path convention](../01-Infrastructure/02-openbao.md#kv-v2-path-convention), and `compose.yaml` fails closed if either key is missing:

| OpenBao Path | Key | Purpose |
| --- | --- | --- |
| `secret/game-servers/ark-ascended` | `SERVER_PASSWORD` | Player join password |
| `secret/game-servers/ark-ascended` | `SERVER_ADMIN_PASSWORD` | Admin and RCON password |

## Minecraft OG

**Stack:** [`game-servers/minecraft-og`](https://github.com/elio42/homelab/tree/main/game-servers/minecraft-og) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/minecraft-og/compose.yaml)) · **Upstream:** [`itzg/docker-minecraft-server`](https://github.com/itzg/docker-minecraft-server) (`itzg/minecraft-server`)

Runs the pinned Fabric `1.20.1` server (`TYPE: "FABRIC"`, `VERSION: "1.20.1"`, `EULA: "TRUE"`) with `MEMORY: "4G"` allocated to the JVM, kept separate from `minecraft-ready` so this modded world remains locked to `1.20.1`. The container adopts `APP_UID`/`APP_GID` (`2000:2000`) via `UID`/`GID` and stores worlds, mods, and configs in `${CONTAINER_DIR:?}/game-servers/minecraft-og/data:/data:Z`.

Game traffic is mapped to non-default host TCP port `25585` (`25585:25565`), keeping `25565` free for a second Minecraft stack. Both `tty: true` and `stdin_open: true` are set so operators can attach to the live console (`docker attach minecraft-og`) or invoke `rcon-cli` inside the container. No OpenBao secrets are used and RCON is not published on the host.

## Minecraft Ready

**Stack:** [`game-servers/minecraft-ready`](https://github.com/elio42/homelab/tree/main/game-servers/minecraft-ready)

Placeholder directory reserved for a second Minecraft server alongside the pinned `1.20.1` Fabric instance in `minecraft-og`. It currently contains only `.gitkeep` and no `compose.yaml`, so Doco-CD auto-discovery ignores it and deploys nothing. Committing a `compose.yaml` (using a non-conflicting host port such as `25565` and a `:Z` bind mount under `${CONTAINER_DIR:?}/game-servers/minecraft-ready/<volume>`) brings it into Doco-CD reconciliation automatically. No OpenBao secrets are configured.

## Satisfactory

**Stack:** [`game-servers/satisfactory`](https://github.com/elio42/homelab/tree/main/game-servers/satisfactory) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/satisfactory/compose.yaml)) · **Upstream:** [`wolveix/satisfactory-server`](https://github.com/wolveix/satisfactory-server) ([`robtme/satisfactory-server`](https://hub.docker.com/r/robtme/satisfactory-server))

Runs the Satisfactory dedicated server on the stable branch (`STEAMBETA=false`, `MAXPLAYERS=8`, `hostname: satisfactory`) using `robtme/satisfactory-server:0.0.0`. The container runs as `PUID`/`PGID` from `homelab.env` (`2000:2000`) and persists saves, blueprints, and configs in `${CONTAINER_DIR:?}/game-servers/satisfactory/config:/config:Z`.

The stack publishes `7777/tcp` (server API/query), `7777/udp` (game traffic, which forces `ark-ascended` onto `7878/udp`), and `8888/tcp` (reliable TCP messaging). It is the only game server with explicit Compose memory bounds under `deploy.resources`, reserving `6G` and capping memory at `10G` so large late-game saves cannot exhaust host RAM. No OpenBao secrets are used; admin and join passwords are set through the in-game Server Manager and stored inside `/config`.

## Space Engineers

**Stack:** [`game-servers/space-engineers`](https://github.com/elio42/homelab/tree/main/game-servers/space-engineers) ([`compose.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/space-engineers/compose.yaml) · [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/space-engineers/.doco-cd.yaml)) · **Upstream:** [`Devidian/docker-spaceengineers`](https://github.com/Devidian/docker-spaceengineers) (`devidian/spaceengineers:winestaging`)

Runs the Windows Space Engineers dedicated server under Wine Staging (`devidian/spaceengineers:winestaging`) as instance `service_01` (`INSTANCE_NAME=service_01`), with `WINEDEBUG=-all` suppressing Wine debug logs. Unlike the other three active stacks that use `0.0.0` placeholder tags, it explicitly tracks the `winestaging` variant tag (allowed by `validate-storage.py` and digest-pinned by Renovate).

Persistent state is split across four `:Z` bind mounts under `${CONTAINER_DIR:?}/game-servers/space-engineers/`: `plugins` (`/appdata/space-engineers/plugins`), `instances` (`/appdata/space-engineers/instances`), `dedicated` (`/appdata/space-engineers/SpaceEngineersDedicated`), and `steamcmd` (`/root/.steam`). Mounting SteamCMD state into `/root/.steam` reflects that the container runs as root internally rather than using `APP_UID`/`APP_GID`. Game traffic uses Compose long-form port syntax with `mode: host` on `27016/udp`:

```yaml
ports:
  - target: 27016
    published: 27016
    protocol: udp
    mode: host
```

[`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/game-servers/space-engineers/.doco-cd.yaml) explicitly sets `name: space-engineers` and maps `kv:secret:game-servers/space-engineers` per the [OpenBao KV v2 path convention](../01-Infrastructure/02-openbao.md#kv-v2-path-convention). `compose.yaml` fails closed if `PUBLIC_IP` is unset, because the image's healthcheck requires the server's public IP address:

| OpenBao Path | Key | Purpose |
| --- | --- | --- |
| `secret/game-servers/space-engineers` | `PUBLIC_IP` | Public IP address required by the container healthcheck |
