---
description: Self-hosted push notification server receiving alerts from homelab backup jobs and local services.
tags:
  - infrastructure
  - notifications
  - monitoring
---

# Gotify

[Gotify](https://gotify.net/) is the push notification server for this homelab, receiving automated alerts from [scheduled backup jobs](./07-backup.md) and host-local consumers. It runs as an early infrastructure stack with its own Docker network so [Nginx Proxy Manager](./04-npm.md) can proxy the web UI and mobile clients over `homelab.shadedtoucan.ch` while local callers post directly to a host port.

| | |
| --- | --- |
| **Stack** | [`infra/gotify`](https://github.com/elio42/homelab/tree/main/infra/gotify) · [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/gotify/compose.yaml) |
| **Upstream** | [gotify/server](https://github.com/gotify/server) ([docs](https://gotify.net/docs/)) |
| **Access / Exposure** | Host port `9875` (plain HTTP API for local consumers); web UI and client traffic proxied via [Nginx Proxy Manager](./04-npm.md) on `homelab.shadedtoucan.ch` |
| **Dependencies** | [OpenBao](./02-openbao.md) (`depends_on: [openbao]` in [`.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/gotify/.doco-cd.yaml)) |

## Configuration & Design Notes

### Networking & Exposure

Gotify is one of the early infrastructure stacks (alongside [OpenBao](./02-openbao.md) and [Authentik](./03-authentik.md)) that defines and owns its own `gotify` Docker network instead of letting [Nginx Proxy Manager](./04-npm.md#per-stack-network-architecture) create it. Nginx Proxy Manager declares `depends_on: [openbao, gotify, authentik]` and attaches to `gotify` as an external network, routing HTTPS traffic for the web UI and clients to `gotify:80`.

[`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/gotify/compose.yaml) also publishes `9875:80` on the host so host scripts and containers outside the `gotify` network can send notifications without depending on the reverse proxy or web UI domain.

The [backup stack](./07-backup.md) (`infra/backup`) does not join the `gotify` network. Its [`common.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/common.sh) error trap posts priority-8 alerts to `${GOTIFY_URL%/}/message` using an `X-Gotify-Key` header, so `GOTIFY_URL` can target either the host-published API port or the reverse-proxied URL.

### Non-Root Identity & Storage

The container runs under the shared non-root identity from [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) (`user: "${APP_UID:?}:${APP_GID:?}"`, UID/GID `2000:2000`, matching the host `apps` user). All state (SQLite database, uploaded app icons, and plugins) is bind-mounted at `${CONTAINER_DIR}/infra/gotify/data:/app/data:Z` on the container SSD with private SELinux relabeling.

Because `gotify/server` runs directly as UID/GID `2000:2000` without adjusting mount ownership on startup, `/var/mnt/ssd-container/infra/gotify/data` must be pre-created and owned by `apps:apps` before the first deploy.

### Defaults & Account Registration

No `GOTIFY_REGISTRATION` or `GOTIFY_DEFAULTUSER_NAME` overrides are set in [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/gotify/compose.yaml), leaving Gotify on its upstream defaults: self-registration is disabled and the initial administrator account is `admin`. Only `TZ` (from `homelab.env`) and `GOTIFY_DEFAULTUSER_PASS` (from OpenBao) are injected.

## Secrets

[Doco-CD](./01-doco-cd.md) pulls the stack's secret from OpenBao following the [KV v2 path convention](./02-openbao.md#kv-v2-path-convention) (`kv:secret:infra/gotify`):

| OpenBao Path | Key | Used By | Purpose |
| --- | --- | --- | --- |
| `secret/infra/gotify` | `GOTIFY_DEFAULTUSER_PASS` | `infra/gotify` | Initial password for the default `admin` account on first boot |
| `secret/infra/backup` | `GOTIFY_URL` | `infra/backup` | Base URL (or `/message` endpoint) targeted by backup error notifications |
| `secret/infra/backup` | `GOTIFY_TOKEN` | `infra/backup` | Application token sent in the `X-Gotify-Key` header by `backup-containers` and `backup-data` |

Application tokens created inside the Gotify UI are stored in each producer's own OpenBao secret path rather than under `secret/infra/gotify`.

## Manual Setup

1. Pre-create the persistent data directory on the host owned by `apps:apps` (`2000:2000`) before first startup:

```bash
sudo install -d -o 2000 -g 2000 /var/mnt/ssd-container/infra/gotify/data
```

2. Seed `GOTIFY_DEFAULTUSER_PASS` at `secret/infra/gotify` in [OpenBao](./02-openbao.md) before [Doco-CD](./01-doco-cd.md) deploys the stack.
3. Add a proxy host in Nginx Proxy Manager on `homelab.shadedtoucan.ch` forwarding to `gotify:80` with WebSockets enabled so the web UI and clients receive live messages.
4. Sign in to the Gotify UI as `admin` and create an application per notification producer (see the [upstream Gotify documentation](https://gotify.net/docs/pushmsg)). Store each generated token in the producer stack's OpenBao path—for backups, set `GOTIFY_URL` and `GOTIFY_TOKEN` under `secret/infra/backup`.

## Quirks & Caveats

- `backup-containers` lists `gotify/gotify` in `cd.doco.job.stop_services` ([Backups](./07-backup.md#doco-cd-job-scheduling--two-stage-split)) so the SQLite database is stopped cleanly before Restic reads it at 03:00. If `backup-containers.sh` fails during that window, `notify_gotify` cannot deliver the alert while Gotify is stopped and logs a warning instead; `backup-data` (04:00) does not stop Gotify and sends failure alerts normally.
- `GOTIFY_DEFAULTUSER_PASS` is only read when Gotify initializes a new database. Changing it in OpenBao later does not update the existing `admin` password; change it through the Gotify UI instead.
- Port `9875:80` is published over plain HTTP on all host interfaces for local API producers. Keep it restricted to trusted LAN/host networks via firewall rules and use Nginx Proxy Manager for TLS-terminated UI and client access.
- [`compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/gotify/compose.yaml) uses the `0.0.0` placeholder tag, which Renovate replaces directly on `main` with the latest digest-pinned release; subsequent major and minor updates under `infra/**` require manual PR review.
