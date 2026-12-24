---
description: Automated container, custom image, and host OS update workflows across Renovate, GitHub Actions, Doco-CD, and uCore.
tags:
  - updates
  - renovate
  - ci
  - ucore
---

# Updates

Container images and GitHub Actions in `elio42/homelab` are updated by Renovate, which opens pull requests validated by CI and automerges eligible changes onto `main`. [Doco-CD](../03-Services/01-Infrastructure/01-doco-cd.md) polls `main` every 60 seconds and applies merged stack changes on the host. The host operating system updates independently through signed immutable uCore images managed by `rpm-ostree`.

## Container Updates (Renovate & CI)

### Self-Hosted Renovate Workflow

Renovate runs inside GitHub Actions via [`.github/workflows/renovate.yaml`](https://github.com/elio42/homelab/blob/main/.github/workflows/renovate.yaml) using a digest-pinned `ghcr.io/renovatebot/renovate` container rather than the hosted Mend Renovate app. Runs are triggered on four events:

- Every 6 hours (`cron: "0 */6 * * *"`)
- Pushes to `main`
- Manual `workflow_dispatch`
- Human edits to the `Dependency Dashboard` issue (checking a box triggers a run; bot edits are ignored)

A shared `renovate` concurrency group with `cancel-in-progress: false` queues overlapping triggers instead of aborting an active run. Before launching Renovate, the workflow mints a short-lived GitHub App token through `actions/create-github-app-token` using the `RENOVATE_APP_ID` and `RENOVATE_APP_PEM` repository secrets and passes it as `RENOVATE_TOKEN`, scoped to `${{ github.repository }}`.

### Digest Pinning & `0.0.0` Onboarding

[`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) extends `config:recommended` and `helpers:pinGitHubActionDigestsToSemver`, with `pinDigests: true`, `prHourlyLimit: 0`, `automergeType: "pr"`, and `internalChecksFilter: "flexible"`. Every container image tag in Compose files is pinned to an immutable `@sha256:...` digest, and GitHub Actions `uses:` references are pinned to commit SHAs with trailing semver comments.

Two package rules bypass release-age soak periods and CI status checks (`automerge: true`, `ignoreTests: true`, `minimumReleaseAge: null`) so newly added dependencies settle immediately onto `main`:

- `pinDigest` appends the missing `@sha256:` digest to any newly tagged image.
- `matchCurrentVersion: "/^0\\.0\\.0$/"` (with `separateMajorMinor: false`) replaces placeholder `:0.0.0` tags with the latest upstream release and its digest.

Because CI rejects untagged images and moving tags such as `latest`, adding a new service with `image: repo/app:0.0.0` passes validation on merge. The resulting push to `main` triggers Renovate immediately, which resolves the latest release, pins its digest, and automerges the update.

### Package Rules

Rules in [`renovate.json`](https://github.com/elio42/homelab/blob/main/renovate.json) are evaluated in order, with later rules overriding earlier ones. The active soak periods are 1 day for patch/digest updates and 2 days for minor updates (the description strings in `renovate.json` still reference earlier 3-day and 7-day values, while the enforced `minimumReleaseAge` fields are `"1 days"` and `"2 days"`).

| Scope / Match | Update Types | Automerge | Release Age | Behavior |
| --- | --- | --- | --- | --- |
| All dependencies | `patch`, `digest` | Yes | 1 day | Automerged after CI passes |
| Outside `infra/**` | `minor` | Yes | 2 days | Automerged after CI passes |
| All dependencies | `major` | No | Default | Manual PR review |
| `infra/**` | `major`, `minor` | No | None (`null`) | Manual PR opened immediately |
| Unpinned digests | `pinDigest` | Yes | None (`null`) | Immediate automerge (`ignoreTests: true`) |
| `:0.0.0` placeholders | Any | Yes | None (`null`) | Immediate upgrade & pin (`separateMajorMinor: false`, `ignoreTests: true`) |
| [Immich](../03-Services/02-Applications/01-apps.md#immich) server & ML (`immich-server`, `immich-machine-learning`) | Any | No | Inherited | Grouped into one `immich` PR (`separateMajorMinor: false`) so both move together |
| [Immich](../03-Services/02-Applications/01-apps.md#immich) Postgres (`ghcr.io/immich-app/postgres`) | Any | No | Inherited | Manual PR only; database compatibility is release-specific |
| [Authentik](../03-Services/01-Infrastructure/03-authentik.md) Postgres (`infra/authentik/**`, `postgres`) | `major`, `minor`, `patch` | Disabled | — | Tag updates disabled (`enabled: false`); stays on `16-alpine` with digest refreshes only |

### CI Validation Before Merge

[`.github/workflows/validate-storage.yaml`](https://github.com/elio42/homelab/blob/main/.github/workflows/validate-storage.yaml) runs on pull requests and pushes to `main` that modify Compose files, `.doco-cd.yaml` files, `.env` files, or the validator itself. It invokes [`.github/scripts/validate-storage.py`](https://github.com/elio42/homelab/blob/main/.github/scripts/validate-storage.py) across four checks:

- `mounts` verifies every bind mount targets an allowed storage path or explicit stack exception.
- `data-dir` checks that shared path variables from `homelab.env` propagate into stacks and are not overridden.
- `selinux` validates `:z`/`:Z` relabeling rules and blocks relabeling on host system paths and top-level storage roots.
- `naming` enforces kebab-case directory, service, and container names, checks the `depends_on` graph for unknown stacks or cycles, and rejects unpinned or moving image tags.

Standard Renovate PRs must pass this workflow before automerge completes.

## Custom Image Releases (`homelab-backup`)

The custom Restic image used by [Backups](../03-Services/01-Infrastructure/07-backup.md) (`ghcr.io/elio42/homelab-backup`) is built and published by [`.github/workflows/build-backup.yaml`](https://github.com/elio42/homelab/blob/main/.github/workflows/build-backup.yaml).

Pull requests touching `infra/backup/image/**` or the workflow file run `bash -n` syntax checks against `common.sh`, `backup-containers.sh`, and `backup-data.sh` followed by a non-pushing Docker build (`push: false`). Pushing a Git tag matching `backup-vX.Y.Z` (or triggering `workflow_dispatch` with an explicit `version` input) builds and pushes `ghcr.io/elio42/homelab-backup` to GHCR tagged as `X.Y.Z` and `sha-<commit>` with `latest` disabled. Once published, Renovate picks up the new tag for `infra/backup/compose.yaml` under the normal `infra/**` rules.

## Host OS Updates (uCore)

The host runs [uCore](https://github.com/ublue-os/ucore) (`ghcr.io/ublue-os/ucore:stable`), an OCI-based immutable operating system layered on Fedora CoreOS and managed with `rpm-ostree`.

At initial installation, [`ucore-autorebase.butane`](https://github.com/elio42/homelab/blob/main/ucore-autorebase.butane) executes a two-step rebase onto the signed image:

1. `ucore-unsigned-autorebase.service` rebases onto `ostree-unverified-registry:ghcr.io/ublue-os/ucore:stable` to fetch the uBlue signing keys, writes `/etc/ucore-autorebase/unverified`, disables itself, and reboots.
2. `ucore-signed-autorebase.service` rebases onto `ostree-image-signed:docker://ghcr.io/ublue-os/ucore:stable`, writes `/etc/ucore-autorebase/signed`, disables itself, and reboots.

After provisioning, uCore's built-in `rpm-ostree` automatic update timer stages new signed OS images into a separate OSTree deployment and applies them on reboot without modifying `/etc`, `/var`, or container storage. The previous deployment remains available on disk and can be restored with `rpm-ostree rollback`.
