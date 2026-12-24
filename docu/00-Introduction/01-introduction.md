---
description: Entry point to the homelab documentation covering system scope, repository layout, and navigation across architecture, services, updates, and backups.
tags:
  - introduction
  - overview
---

# Homelab Introduction

## What This Is

This site documents the self-hosted homelab at `homelab.shadedtoucan.ch`, a mostly declarative single-server setup running immutable [uCore](https://github.com/ublue-os/ucore) (Fedora CoreOS). Workloads are defined as Docker Compose stacks in the public [`elio42/homelab`](https://github.com/elio42/homelab) repository and deployed continuously by [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md). Secrets stay outside Git in a TPM 2.0-backed [OpenBao](../03-Services/01-Infrastructure/02-openbao.md) instance and are injected at deploy time, while HTTP services sit behind [Nginx Proxy Manager](../03-Services/01-Infrastructure/04-npm.md) with [Authentik](../03-Services/01-Infrastructure/03-authentik.md) providing SSO and forward authentication.

## Documentation Scope

Configuration and documentation are split across two public repositories. [`elio42/homelab`](https://github.com/elio42/homelab) is the source of truth for the actual Compose files, Butane config, and CI checks, while this site ([`elio42/homelab-docu`](https://github.com/elio42/homelab-docu)) documents the design decisions, cross-service wiring, secret paths, and manual setup steps that Git cannot express.

## Where to Start

| Area | Page | Focus |
| --- | --- | --- |
| Overview | [Architecture](../01-Overview/01-architecture.md) | Repository conventions, storage tiers, per-stack network isolation, SELinux rules, and stack lifecycle. |
| Overview | [Hardware](../01-Overview/02-hardware.md) | Primary server (`homelab42`), storage drives, Raspberry Pi backup nodes, and external Ollama host. |
| Overview | [Bootstrapping](../01-Overview/03-bootstrapping.md) | Host provisioning on uCore, disk mounts, and initial stack bring-up. |
| Infrastructure | [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md) | GitOps polling, stack discovery, deployment ordering, and secret injection. |
| Infrastructure | [OpenBao](../03-Services/01-Infrastructure/02-openbao.md) | TPM 2.0 auto-unseal, KV v2 secret paths, and online Raft snapshots. |
| Infrastructure | [Authentik](../03-Services/01-Infrastructure/03-authentik.md) | Identity provider, OIDC, and forward authentication. |
| Infrastructure | [Nginx Proxy Manager](../03-Services/01-Infrastructure/04-npm.md) | Reverse proxy for `*.homelab.shadedtoucan.ch` and per-stack bridge networks. |
| Workloads | [Applications](../03-Services/02-Applications/01-apps.md) | Self-hosted user stacks covering media, photos, home automation, and utilities. |
| Workloads | [Game Servers](../03-Services/02-Applications/02-game-servers.md) | Dedicated game server stacks and non-HTTP port publishing. |
| Workloads | [Development](../03-Services/02-Applications/03-development.md) | Test `-dev` stacks and direct port exposure. |
| Operations | [Updates](../04-Updates/01-updates.md) | Renovate digest pinning, CI checks, custom backup image releases, and uCore OS updates. |
| Operations | [Backups](../05-Backups/01-backups.md) | Restic backup targets, exclusions, two-stage nightly schedule, and OpenBao snapshots. |

Additional infrastructure services (WireGuard, Samba, Backups, Gotify) are listed in the sidebar under Infrastructure. For questions or feedback, see [Contact](../99-contact/contact.md).
