---
description: Reverse proxy and TLS termination gateway for *.homelab.shadedtoucan.ch with per-stack network isolation.
tags:
  - infrastructure
  - reverse-proxy
  - networking
  - tls
---

# Nginx Proxy Manager

[Nginx Proxy Manager](https://nginxproxymanager.com/) (NPM) is the reverse proxy and TLS termination gateway for `*.homelab.shadedtoucan.ch`. All HTTP-facing infrastructure UIs and application stacks are routed through NPM rather than publishing host ports directly. [Doco-CD](./01-doco-cd.md) deploys it after [OpenBao](./02-openbao.md), [Gotify](./08-gotify.md), and [Authentik](./03-authentik.md), and before the `apps`, `game-servers`, and `dev` categories.

| | |
| --- | --- |
| **Stack** | [`infra/npm`](https://github.com/elio42/homelab/tree/main/infra/npm) · [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml) |
| **Upstream** | [NginxProxyManager/nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager) ([docs](https://nginxproxymanager.com/guide/)) |
| **Access / Exposure** | Host ports `80` (HTTP) and `443` (HTTPS) on all interfaces; admin UI `81` bound to `127.0.0.1` only (reach it through its own proxy host, or an [SSH tunnel](#admin-ui-access-ssh-tunnel)) |
| **Dependencies** | [OpenBao](./02-openbao.md), [Gotify](./08-gotify.md), [Authentik](./03-authentik.md) (`depends_on: [openbao, gotify, authentik]` in [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/.doco-cd.yaml)); container SSD mount (`CONTAINER_DIR`) |

## Configuration & Design Notes

### Per-Stack Network Architecture

NPM does not share a single flat `proxy` network across services. Instead, every proxied stack gets its own dedicated Docker bridge network, and `npm` is the only container attached to more than one stack network. Stacks cannot reach each other directly, and multi-container stacks attach only their HTTP-facing service to the stack network while keeping databases, caches, and workers on Compose's private `default` network.

Network ownership is split into two tiers in [`infra/npm/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml) so deployment order stays acyclic and broken apps cannot block the reverse proxy:

```yaml
# Proxy hosts must target container names (e.g. immich-server:2283), never service keys.
networks:
  # Early stacks own their networks and deploy before npm.
  openbao:
    external: true
  gotify:
    external: true
  authentik:
    external: true

  # Application networks are defined here and consumed by the applications
  bittorrent:
    name: bittorrent
  # ...one network per proxied app stack
```

- Early infrastructure stacks (`openbao`, `gotify`, `authentik`) define and own their own networks. [`infra/npm/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/.doco-cd.yaml) declares `depends_on: [openbao, gotify, authentik]` so those networks exist before NPM starts and joins them as `external: true`.
- Proxied application stacks (`bittorrent`, `homepage`, `immich`, `jellyfin`, `media-management`, `open-webui`, `synapse`) have their networks created and owned by NPM. Each application stack references its network as `external: true`, and the root [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/.doco-cd.yaml) sets `depends_on: [npm]` on `apps`, `game-servers`, and `dev` so NPM creates those networks first. Marking the network `external: true` is intentionally fail-closed: if NPM has not created `<stack>` yet, the application deploy fails with *"declared as external, but could not be found"* rather than silently creating an isolated network of its own.

Because NPM sits on ten Docker networks simultaneously, Compose service keys such as `server` or `vpn` collide across stacks. Proxy hosts must always target the host-unique `container_name` (enforced by [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) as `<stack>` for single-service stacks or `<stack>-<service>` otherwise), never a service key. For VPN-routed stacks that use `network_mode: "service:vpn"` (`bittorrent` and `media-management`), proxied apps share the Gluetun container's network namespace and are addressed via `bittorrent-vpn` or `media-management-vpn`.

Stacks that do not proxy HTTP over Docker bridge networks stay off NPM: [Doco-CD](./01-doco-cd.md) (internal polling only), [Samba](./06-samba.md) (TCP `445`), [Backups](./07-backup.md), [Game Servers](../02-Applications/02-game-servers.md), [`dev/jellyfin-dev`](../02-Applications/03-development.md#jellyfin-dev) (published directly on host port `8098`), and host-networked apps ([Home Assistant](../02-Applications/01-apps.md#home-assistant) / `esphome` and [UpSnap](../02-Applications/01-apps.md#upsnap), which require `network_mode: host` for mDNS, SSDP, and Wake-on-LAN).

### Ports, Storage & Database Backend

[`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/compose.yaml) publishes `80:80` (HTTP) and `443:443` (HTTPS) on all interfaces, and the admin web UI as `127.0.0.1:81:81`, so it is not reachable from the LAN. No TCP/UDP stream ports are published.

NPM runs with its built-in SQLite backend (`/data/database.sqlite` by default; `DB_SQLITE_FILE` and `DISABLE_IPV6` remain commented out) rather than a separate MariaDB/MySQL container. All persistent state lives on the container SSD under `${CONTAINER_DIR}/infra/npm/` with private SELinux relabeling (`:Z`):

- `${CONTAINER_DIR}/infra/npm/data:/data:Z` stores the SQLite database, generated Nginx vhost files, access lists, custom location snippets, and logs.
- `${CONTAINER_DIR}/infra/npm/letsencrypt:/etc/letsencrypt:Z` stores Let's Encrypt account keys, certificates, and renewal configuration.

No custom Nginx configuration files or snippets are bind-mounted from Git; `TZ` (from [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env)) is the only active environment variable.

### Image Pinning & Updates

`compose.yaml` currently specifies `jc21/nginx-proxy-manager:0.0.0`. [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) automatically replaces `0.0.0` placeholder tags directly on `main` with the latest digest-pinned release, after which major and minor updates under `infra/**` require manual PR review while patch and digest refreshes automerge after the soak period.

## Secrets

NPM pulls no secrets from [OpenBao](./02-openbao.md): [`infra/npm/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/npm/.doco-cd.yaml) omits `external_secrets_paths` and `compose.yaml` expects no secret environment variables.

Sensitive state used by NPM itself—the admin UI credentials and the DNS provider API token used for Let's Encrypt DNS-01 certificate issuance—is entered in the NPM UI and stored on disk inside `${CONTAINER_DIR}/infra/npm/data` and `${CONTAINER_DIR}/infra/npm/letsencrypt`.

## Manual Setup & Click-Ops

Proxy hosts, SSL certificates, access lists, and custom Nginx snippets are managed in the NPM web UI rather than committed to Git. Standard proxy host creation and Let's Encrypt certificate workflows are covered in the [upstream NPM guide](https://nginxproxymanager.com/guide/); the homelab-specific details are:

1. After initial deploy, open an [SSH tunnel](#admin-ui-access-ssh-tunnel) and browse to `http://localhost:8181` to create the NPM administrator account.
2. Request a wildcard Let's Encrypt certificate for `*.homelab.shadedtoucan.ch` (and the apex if needed) using a DNS-01 challenge so internal services receive valid TLS certificates without exposing port `80` to the public internet.
3. Create proxy hosts targeting container names on their respective networks (see the target table below), enabling WebSockets where required.
4. For services gated behind [Authentik](./03-authentik.md) forward authentication instead of native OIDC, attach an Authentik Proxy Provider backed by the embedded outpost and add Authentik's Nginx Proxy Manager forward-auth snippet in the proxy host's Advanced tab. Point the `/outpost.goauthentik.io` upstream directly at `http://authentik-server:9000/outpost.goauthentik.io`, which resolves over the shared `authentik` Docker network without leaving the host.
5. For Homepage, set `HOMEPAGE_ALLOWED_HOSTS` in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) to match the hostname configured in NPM. For BitTorrent, Gluetun's `FIREWALL_OUTBOUND_SUBNETS` includes `172.16.0.0/12` and `FIREWALL_INPUT_PORTS=9091` so NPM can reach Transmission over the `bittorrent` bridge subnet.

6. Optionally add a proxy host for NPM itself (for example `npm.homelab.shadedtoucan.ch`) forwarding to `127.0.0.1:81` (NPM's own nginx serves the admin UI inside the same container), protected by Authentik forward auth. Keep the [SSH tunnel](#admin-ui-access-ssh-tunnel) as the fallback, because this proxy host is unreachable whenever NPM's config or Authentik is broken.

| Service | Forward Target | Notes |
| --- | --- | --- |
| [Authentik](./03-authentik.md) | `authentik-server:9000` | Enable WebSockets; see [Authentik manual setup](./03-authentik.md#manual-setup--click-ops) |
| [OpenBao](./02-openbao.md) | `openbao:8200` | Plain HTTP backend (`tls_disable = 1` in `config.hcl`) |
| [Gotify](./08-gotify.md) | `gotify:80` | Enable WebSockets for live message push |
| Application stacks | `<container_name>:<port>` | Target `immich-server:2283`, `bittorrent-vpn:9091`, `media-management-vpn:<port>`, or `<stack>:<port>` for single-service apps |

### Admin UI access (SSH tunnel)

Port `81` is published only on the host's loopback address, so it is reachable from the server itself but not from the LAN. From a workstation, forward it through SSH:

```bash
ssh -L 8181:127.0.0.1:81 core@<server>
```

Then open `http://localhost:8181`. Access ends when the SSH session closes. Use this for the first-time setup (before any proxy host exists) and as the recovery path when the NPM proxy host for the admin UI, or Authentik in front of it, is broken.

## Quirks & Caveats

- Deploying `compose.yaml` before Renovate replaces the `jc21/nginx-proxy-manager:0.0.0` placeholder tag will fail to pull the image.
- Onboarding a new proxied application stack requires editing two files: add the stack's network to both `services.npm.networks` and top-level `networks:` (`name: <stack>`) in `infra/npm/compose.yaml`, and reference it as `external: true` in the application's `compose.yaml`. Because `apps` depends on `[npm]`, Doco-CD updates NPM and creates the network before starting the application.
- [`infra/backup/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/backup/compose.yaml) ([Backups](./07-backup.md#doco-cd-job-scheduling--two-stage-split)) does not include `npm/npm` in `cd.doco.job.stop_services`, so the nightly 03:00 `backup-containers` job snapshots `${CONTAINER_DIR}/infra/npm/data` while NPM's SQLite database is running (unlike `authentik` and `gotify`).
- The admin UI (port `81`) is bound to `127.0.0.1` on the host. Day-to-day access goes through NPM's own proxy host (see [Admin UI access](#admin-ui-access-ssh-tunnel)); the SSH tunnel is the way in whenever that proxy host or Authentik is broken. Firewall rules would not help here: Docker-published ports bypass firewalld.
- In the root `.doco-cd.yaml`, `game-servers` and `dev` declare `depends_on: [npm]` alongside `apps` even though none of their stacks currently join NPM networks. If NPM fails to deploy, Doco-CD holds those categories as well.
- `home-assistant` (with `esphome`) and `upsnap` run with `network_mode: host` and do not join NPM bridge networks; if proxied through NPM, they must be targeted via the host interface rather than a Docker container name.

:::warning Verify Startup Without Backends
Because NPM deploys before `apps/`, confirm on the VM that Nginx Proxy Manager starts cleanly when proxied application backend containers are not yet running.
:::
