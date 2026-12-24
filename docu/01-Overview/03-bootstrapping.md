---
description: End-to-end bare-metal bring-up runbook for uCore, storage mounts, TPM 2.0 unseal key sealing, Doco-CD, OpenBao, and initial UI setup.
tags:
  - overview
  - bootstrapping
  - ucore
  - installation
---

# Bootstrapping

Every stack declared in [`elio42/homelab`](https://github.com/elio42/homelab) deploys automatically once the host OS, persistent storage mounts, TPM 2.0 unseal key, and Doco-CD/OpenBao handshake are in place. This runbook covers that one-time manual bring-up sequence in order, delegating per-service details to the respective service pages.

## 1. Transpile Ignition & Install uCore

1. Copy [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) locally, generate a `yescrypt` password hash, and replace the `password_hash: "---"` placeholder for `core` without committing the real hash:

   ```bash
   mkpasswd --method=yescrypt
   ```

   This password is used for Cockpit login, physical console recovery, and password-protected `sudo` (`/etc/sudoers.d/coreos-sudo-group`).

2. Transpile the local Butane file to an Ignition config (`.ign`) and install Fedora CoreOS onto the boot disk (see [Hardware](./02-hardware.md)):

   ```bash
   butane --strict ucore-autorebase.local.butane > ucore-autorebase.ign
   sudo coreos-installer install /dev/<boot-disk> --ignition-file ucore-autorebase.ign
   ```

3. Boot the installed host and wait for two automatic reboots:
   - `ucore-unsigned-autorebase.service` runs `rpm-ostree rebase` to the unsigned `ghcr.io/ublue-os/ucore:stable` OCI image, writes `/etc/ucore-autorebase/unverified`, disables itself, and reboots.
   - `ucore-signed-autorebase.service` then rebases onto the signed `ostree-image-signed:docker://ghcr.io/ublue-os/ucore:stable` image, writes `/etc/ucore-autorebase/signed`, disables itself, and reboots again.

Alongside the rebase, Butane provisions:

- Hostname `homelab42`, `KEYMAP=sg`, `/etc/localtime` set to `Europe/Zurich`, and the non-root `apps` user and group (`2000:2000`, `/sbin/nologin`, no home directory).
- `cockpit.service` enabled on port `9090` (uCore ships Cockpit as a privileged Podman container, `cockpit-ws`, and disables `docker.socket` by preset).
- `/etc/docker/daemon.json` with `"no-new-privileges": true`.
- `/etc/openbao`, `/etc/doco-cd/secrets/openbao-token` (pre-seeded with `"uninitialized"` so the read-only bind mount resolves on first boot), and `openbao-tpm-unseal.service`.
- Systemd drop-ins binding both `docker.service` (`enabled: false`) and `docker.socket` to `var-mnt-ssd\x2dcontainer.mount` (`BindsTo=`/`After=`), plus `Wants=docker.service` on the mount unit—see [Unmounted Filesystem Protection](./01-architecture.md#unmounted-filesystem-protection).

Systemd mount unit names escape `/` as `-` and literal `-` as `\x2d`, which is why `/var/mnt/ssd-container` maps to `var-mnt-ssd\x2dcontainer.mount` (verified with `systemd-escape --path --suffix=mount /var/mnt/ssd-container`).

## 2. Mount Storage & Pre-Create Non-Root Directories

1. Create the three mountpoint directories under `/var/mnt` (see [Storage Layout & Mount Protection](./01-architecture.md#storage-layout--mount-protection)) and mark them immutable before mounting so writes fail closed if a disk is absent:

   ```bash
   sudo mkdir -p /var/mnt/ssd-container /var/mnt/hdd-storage /var/mnt/backup-array
   sudo chattr +i /var/mnt/ssd-container /var/mnt/hdd-storage /var/mnt/backup-array
   ```

2. Format (on new disks) and mount the filesystems through Cockpit (`https://<host>:9090`) or `/etc/fstab`. Mounting `/var/mnt/ssd-container` triggers `docker.service` automatically via `Wants=docker.service`. Verify both the mount and Docker:

   ```bash
   mountpoint /var/mnt/ssd-container && systemctl is-active docker.service
   ```

3. Pre-create `2000:2000`-owned state directories for stacks that run as `apps` without adjusting ownership on startup (see [Non-Root Container Identity](./01-architecture.md#non-root-container-identity)), and set ownership on the shared HDD directories:

   ```bash
   sudo install -d -o 2000 -g 2000 \
     /var/mnt/ssd-container/apps/jellyfin/config \
     /var/mnt/ssd-container/apps/jellyfin/cache \
     /var/mnt/ssd-container/dev/jellyfin-dev/config \
     /var/mnt/ssd-container/dev/jellyfin-dev/cache \
     /var/mnt/ssd-container/apps/synapse/data \
     /var/mnt/ssd-container/infra/gotify/data

   sudo chown -R 2000:2000 /var/mnt/hdd-storage/Jellyfin_Media
   sudo chown -R 1000:1000 /var/mnt/hdd-storage/Data
   ```

   `/var/mnt/hdd-storage/Data` requires UID `1000` to match `UID_elio: 1000` in Samba. If restoring existing state into any of the `2000:2000` directories above, re-run `chown -R 2000:2000` after the restore.

## 3. Seal OpenBao Unseal Key into TPM 2.0

Complete [Seal the Static Unseal Key into TPM 2.0](../03-Services/01-Infrastructure/02-openbao.md#1-seal-the-static-unseal-key-into-tpm-20) before bootstrapping Doco-CD so `/etc/openbao/unseal.key.cred` is created and `openbao-tpm-unseal.service` decrypts `/run/openbao/unseal.key` into RAM.

Do not skip or reorder this step: `openbao-tpm-unseal.service` has `ConditionPathExists=/etc/openbao/unseal.key.cred`, and if the `openbao` container starts before `/run/openbao/unseal.key` exists as a file, Docker creates an empty directory at that path and blocks subsequent decryption until the directory is removed and the container recreated.

## 4. Bootstrap Doco-CD

Run the one-shot bootstrap sequence in [Doco-CD — Initial Bootstrap](../03-Services/01-Infrastructure/01-doco-cd.md#initial-bootstrap) to create the external `doco-cd-data` volume and execute `apply-self --bootstrap`.

Errors reported for secret-backed stacks during this run are expected because OpenBao is not initialized yet. The bootstrap container still deploys the pinned `infra/doco-cd` stack and `infra/openbao` before exiting.

## 5. Initialize OpenBao, Connect Doco-CD & Seed Secrets

1. Follow [Initialize OpenBao & Enable KV v2](../03-Services/01-Infrastructure/02-openbao.md#2-initialize-openbao--enable-kv-v2) to initialize the vault, store the recovery keys and initial root token offline, and enable the `secret` KV v2 engine.
2. Create a read-only policy/token per [Connect Doco-CD](../03-Services/01-Infrastructure/02-openbao.md#3-connect-doco-cd) and write the token to `/etc/doco-cd/secrets/openbao-token` per [Doco-CD — Connecting OpenBao](../03-Services/01-Infrastructure/01-doco-cd.md#connecting-openbao). Doco-CD re-reads the token file on its next poll without a restart.
3. Populate each stack's required `secret/<category>/<stack>` path in OpenBao as listed in the `Secrets` section of each service page.

Within 60 seconds, Doco-CD reconciles the remaining stacks automatically in `depends_on` order (`openbao` → early infrastructure stacks → `npm` → `apps`, `game-servers`, and `dev`).

## 6. First-Time UI Configuration

Once Doco-CD finishes bringing up the stacks, complete the remaining one-time configuration outside Git:

- **[Nginx Proxy Manager](../03-Services/01-Infrastructure/04-npm.md#manual-setup--click-ops)**: Open an SSH tunnel to the admin UI (`ssh -L 8181:127.0.0.1:81 core@<server>`, then `http://localhost:8181`; port `81` is bound to `127.0.0.1` only), create the admin account, request a wildcard DNS-01 certificate for `*.homelab.shadedtoucan.ch`, and add proxy hosts targeting `<container_name>:<port>`.
- **[Authentik](../03-Services/01-Infrastructure/03-authentik.md#manual-setup--click-ops)**: Complete initial admin setup at `/if/flow/initial-setup/` and configure OIDC and Proxy providers.
- **[Gotify](../03-Services/01-Infrastructure/08-gotify.md#manual-setup)**: Sign in as `admin`, create application tokens for notification producers, and store `GOTIFY_URL` and `GOTIFY_TOKEN` under `secret/infra/backup`.
- **Homepage**: Uncomment and set `HOMEPAGE_ALLOWED_HOSTS` in [`homelab.env`](https://github.com/elio42/homelab/blob/main/homelab.env) to match the NPM proxy hostname for Homepage.
- **BitTorrent (optional)**: If using `apps/bittorrent`, place `update-transmission.sh` at `/var/mnt/ssd-container/apps/bittorrent/vpn/update-transmission.sh` for Gluetun's `VPN_PORT_FORWARDING_UP_COMMAND` hook.

Day-2 image/OS updates and scheduled backup procedures are documented in [Updates](../04-Updates/01-updates.md) and [Backups](../05-Backups/01-backups.md).
