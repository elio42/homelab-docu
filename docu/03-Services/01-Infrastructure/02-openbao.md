---
description: Secret store with Raft storage and TPM 2.0 static auto-unseal feeding Doco-CD stack deployments.
tags:
  - infrastructure
  - secrets
  - security
---

# OpenBao

[OpenBao](https://openbao.org/) is the central secret store for the homelab. It holds credentials and configuration secrets under a KV v2 engine that [Doco-CD](./01-doco-cd.md) reads at deploy time and injects into Compose environments. A single-node Raft backend stores encrypted state on the container SSD, and a TPM 2.0-backed static seal unseals the vault automatically on boot so secret-backed stacks start without manual intervention.

| | |
| --- | --- |
| **Stack** | [`infra/openbao`](https://github.com/elio42/homelab/tree/main/infra/openbao) · [`config.hcl`](https://github.com/elio42/homelab/blob/main/infra/openbao/config.hcl) |
| **Upstream** | [openbao/openbao](https://github.com/openbao/openbao) ([docs](https://openbao.org/docs/)) |
| **Access / Exposure** | Host port `8200` (plain HTTP API for Doco-CD and host-local access); web UI proxied via [Nginx Proxy Manager](./04-npm.md) on `homelab.shadedtoucan.ch` |
| **Dependencies** | None in Doco-CD (deploys first alongside [Doco-CD](./01-doco-cd.md)); host-level TPM 2.0 unseal service and container SSD mount |

## Configuration & Design Notes

### TPM 2.0 Static Auto-Unseal

[`config.hcl`](https://github.com/elio42/homelab/blob/main/infra/openbao/config.hcl) uses OpenBao's `static` seal pointing to a key file bind-mounted read-only from `/run/openbao/unseal.key`:

```hcl
seal "static" {
  current_key_id = "homelab-v1"
  current_key    = "file:///openbao/unseal.key"
}
```

The plaintext unseal key is never written to persistent storage. Instead, it is sealed against the host's TPM 2.0 chip at `/etc/openbao/unseal.key.cred`. During boot, `openbao-tpm-unseal.service` in [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) runs after `tpm2.target` and before `docker.service`:

```ini
ExecStart=/usr/bin/systemd-creds decrypt --name=openbao-unseal /etc/openbao/unseal.key.cred /run/openbao/unseal.key
ExecStartPost=/usr/bin/chmod 0444 /run/openbao/unseal.key
ExecStartPost=/usr/bin/chcon -t container_file_t /run/openbao/unseal.key
```

Because `/run/openbao` resides on `tmpfs` in RAM, the decrypted key disappears on power loss or reboot. Running `chcon -t container_file_t` applies the SELinux context directly to the decrypted file so the container can read the bind mount without using `:Z` on `/run/`.

### Storage Backend & Backup Handling

OpenBao runs with integrated Raft storage (`node_id = "homelab-1"`) writing to `/openbao/file`, mapped to `${CONTAINER_DIR}/infra/openbao/data` on the container SSD (with logs at `${CONTAINER_DIR}/infra/openbao/logs`). Both `api_addr` (`http://127.0.0.1:8200`) and `cluster_addr` (`http://127.0.0.1:8201`) stay on loopback for this single-node setup.

The scheduled `backup-containers` job in [Backups](./07-backup.md#repositories-exclusions--retention) ([`backup-containers.sh`](https://github.com/elio42/homelab/blob/main/infra/backup/image/backup-containers.sh)) explicitly excludes `${CONTAINER_DIR}/infra/openbao/data` from file-level Restic backups and does not stop the `openbao` container. Backing up live Raft files directly risks an inconsistent snapshot; state backups use OpenBao's online Raft snapshot command instead.

### Networking, TLS & Deployment Order

[`config.hcl`](https://github.com/elio42/homelab/blob/main/infra/openbao/config.hcl) enables the built-in web UI (`ui = true`) and binds `0.0.0.0:8200` with `tls_disable = 1`. [`infra/openbao/compose.yaml`](https://github.com/elio42/homelab/blob/main/infra/openbao/compose.yaml) publishes `8200:8200` on the host so [Doco-CD](./01-doco-cd.md) can reach `http://host.docker.internal:8200` over the Docker host gateway without joining the `openbao` network, which does not exist until OpenBao is deployed.

[`infra/openbao/.doco-cd.yaml`](https://github.com/elio42/homelab/blob/main/infra/openbao/.doco-cd.yaml) declares `name: openbao` with no `depends_on` so it starts before every secret-consuming stack. Infrastructure stacks that pull secrets ([Authentik](./03-authentik.md), [Gotify](./08-gotify.md), [Backups](./07-backup.md), [Samba](./06-samba.md)) depend on `[openbao]`. OpenBao also owns its own `openbao` Docker network; [Nginx Proxy Manager](./04-npm.md#per-stack-network-architecture) depends on `[openbao, gotify, authentik]`, attaches to that network as `external: true`, and terminates TLS for browser access to the UI on `homelab.shadedtoucan.ch`.

### Memory Locking & Image Pinning

`disable_mlock = true` is set in `config.hcl`, avoiding the need to grant `IPC_LOCK` to the container and keeping it compatible with the host's `"no-new-privileges": true` Docker daemon default. `compose.yaml` also sets `mem_swappiness: 0` (host support still needs verification; see below).

The container image is digest-pinned in `compose.yaml`, and Renovate leaves major and minor updates under `infra/**` for manual review.

## Secrets & Access Control

### KV v2 Path Convention

All application and infrastructure secrets live under the `secret` KV v2 mount using paths that mirror the repository directory layout:

```text
secret/<category>/<stack>
```

Stacks reference their path in `<category>/<stack>/.doco-cd.yaml` via Doco-CD's `external_secrets_paths` syntax (`kv:secret:<category>/<stack>`, for example `kv:secret:apps/immich` or `kv:secret:infra/backup`). In `compose.yaml`, every secret-backed environment variable fails closed if absent:

```yaml
DB_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD must be set in OpenBao (secret/apps/immich)}
```

### Credentials & Policies

No OpenBao policy HCL files are committed in the repository; access policies and tokens are managed directly in OpenBao after initialization.

| Artifact | Location | Purpose |
| --- | --- | --- |
| Static unseal key (sealed) | `/etc/openbao/unseal.key.cred` | TPM 2.0-encrypted credential decrypted on boot to `/run/openbao/unseal.key` |
| Doco-CD access token | `/etc/doco-cd/secrets/openbao-token` | Read-only token mounted into [Doco-CD](./01-doco-cd.md) to resolve `external_secrets_paths` under `secret/` |
| Recovery keys & initial root token | Offline storage (outside host) | Generated by `bao operator init`; required for break-glass administrative operations and re-keying |

Because `seal "static"` handles unsealing automatically, initialization issues recovery keys rather than Shamir unseal keys. The Doco-CD token only needs read access to `secret/data/*` and `secret/metadata/*`; keep the initial root token offline and avoid writing it to `/etc/doco-cd/secrets/openbao-token` for routine reconciliation.

## Manual Setup & Operations

### 1. Seal the Static Unseal Key into TPM 2.0

Before `openbao` starts on a fresh host, generate a 32-byte key directly into `systemd-creds` so plaintext never hits disk, then trigger the unseal service to populate `/run/openbao/unseal.key`:

```bash
openssl rand 32 | sudo systemd-creds encrypt \
  --with-key=tpm2 \
  --name=openbao-unseal \
  - /etc/openbao/unseal.key.cred

sudo systemctl start openbao-tpm-unseal.service
```

Keep an offline copy of the raw 32-byte key material if you need to restore Raft snapshots on different hardware, because the TPM-sealed `.cred` file is bound to the motherboard's TPM 2.0 chip.

### 2. Initialize OpenBao & Enable KV v2

Once [Doco-CD](./01-doco-cd.md) deploys the `openbao` container, initialize the vault and enable the `secret` KV v2 mount:

```bash
sudo docker exec -e BAO_ADDR=http://127.0.0.1:8200 openbao \
  bao operator init

sudo docker exec -e BAO_ADDR=http://127.0.0.1:8200 -e BAO_TOKEN="<ROOT_OR_ADMIN_TOKEN>" openbao \
  bao secrets enable -path=secret kv-v2
```

Save the recovery keys and initial root token offline. OpenBao auto-unseals immediately using `/openbao/unseal.key`.

### 3. Connect Doco-CD

Create a policy allowing `read` on `secret/data/*` and `secret/metadata/*`, mint a token bound to that policy, and write it to `/etc/doco-cd/secrets/openbao-token` as documented in [Doco-CD](./01-doco-cd.md#connecting-openbao). Once the token is in place, populate stack secrets under `secret/<category>/<stack>` via the UI or `bao kv put`.

### 4. Online Raft Snapshots

Because the live Raft directory is excluded from Restic container backups, take atomic snapshots directly through the OpenBao CLI and copy the resulting `.snap` file to off-host backup storage:

```bash
sudo docker exec -e BAO_ADDR=http://127.0.0.1:8200 -e BAO_TOKEN="<SNAPSHOT_TOKEN>" openbao \
  bao operator raft snapshot save /openbao/file/backup.snap
```

## Quirks & Caveats

- `compose.yaml` sets `mem_swappiness: 0`, which still needs verification on this host. On cgroup v2 hosts (Fedora CoreOS / uCore), Docker's `mem_swappiness` setting is not enforced by the kernel memory controller, and `disable_mlock = true` disables `mlock()`. Preventing secret pages from swapping therefore depends on host swap configuration rather than container flags.
- `openbao-tpm-unseal.service` guards execution with `ConditionPathExists=/etc/openbao/unseal.key.cred`. If the `openbao` container starts before that credential exists, Docker creates `/run/openbao/unseal.key` as an empty directory, causing subsequent decryption or bind mounts to fail until the directory is removed and the container is recreated.
- `openbao-tpm-unseal.service` sets `/run/openbao/unseal.key` to mode `0444` so the unprivileged process inside the container can read the bind mount without host UID mapping. Any local user on the host can read that file while the system is booted.
- `/run/openbao/unseal.key` is explicitly allowlisted in [`validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) because system paths under `/run/` cannot use `:z` or `:Z` relabeling; SELinux access depends on `chcon -t container_file_t` running in `openbao-tpm-unseal.service`.
- Publishing `8200:8200` on all interfaces with `tls_disable = 1` is required so Doco-CD can connect via `host.docker.internal:8200` over the Docker bridge gateway. Rely on host/LAN firewall rules to keep port `8200` off untrusted networks, and use Nginx Proxy Manager for TLS-terminated UI access.
- Excluding `${CONTAINER_DIR}/infra/openbao/data` from `backup-containers.sh` means the nightly container backup does not capture OpenBao state. Recovery after disk or TPM failure requires an external Raft snapshot plus the offline recovery keys and static unseal key material.
