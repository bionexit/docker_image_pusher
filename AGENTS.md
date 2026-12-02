# AGENTS.md

## What this repo is
A GitHub Actions-only tool that mirrors Docker images from upstream registries into an Aliyun private registry. It downloads and runs Aliyun `image-syncer`, so images are copied registry-to-registry — no Docker daemon, no local image storage, no `maximize-build-space`. There is no application code, package manager, build, test, or lint step. The two files that matter are:

- `images.txt` — the input list (the only file normally edited).
- `.github/workflows/docker.yaml` — the entire implementation (bash inside a GitHub Actions job).

`README.md` and `doc/` are Chinese usage docs/screenshots; they describe behavior, but the workflow is the source of truth.

## How changes ship
- Workflow runs on `push` to `main` and `workflow_dispatch` only; other branches do not trigger it.
- Editing `images.txt` and pushing to `main` is the normal way to publish images. There is no local build or test command to run.
- After a successful sync the workflow comments the source line out (`# `), appends/updates its final target name, and auto-commits `images.txt` back to the branch with `[skip ci]` (needs `permissions: contents: write`). Commented lines are skipped on later runs; failed lines stay active.
- Requires four repo secrets: `ALIYUN_REGISTRY`, `ALIYUN_NAME_SPACE`, `ALIYUN_REGISTRY_USER`, `ALIYUN_REGISTRY_PASSWORD`.
- Optional `DOCKERHUB_USERNAME` + `DOCKERHUB_TOKEN` (Docker Hub Personal Access Token) raise Docker Hub pull limits. They are applied to `docker.io`, `registry-1.docker.io`, and `docker.getcollate.io` (which uses Docker Hub auth). Without them, public Docker Hub images can fail with `toomanyrequests`.
- To verify a change, either push to `main`/dispatch the `Docker` workflow, or replicate the bash loop locally with `image-syncer` and the same env vars. Do not claim success without an Action run or an actual registry-to-registry sync.

## images.txt rules
Each non-blank, non-comment line is an image spec; the workflow syncs it registry-to-registry with `image-syncer`, then writes the final target name back onto the line.

- Comments: line whose first non-space char is `#`. Keep old images commented out rather than deleting them.
- Format: `[--platform=<os/arch>] <image> [<recorded-target>]`
  - `<image>` is the **first non-flag token**; it is the source reference for `image-syncer`.
  - `<recorded-target>` is an optional **second non-flag token** the workflow appends/updates after a successful sync (e.g. `openmetadata_ingestion:2.1.0`). It is ignored for sync/naming and only kept as a record.
  - More than two non-flag tokens is a parse error.
- Custom registries are supported (Docker Hub, gcr.io, ghcr.io, k8s.gcr.io, etc.), anonymously unless auth is configured. Tags default to `latest` if omitted (added explicitly so `image-syncer` does not copy every tag).
- `@sha256:` digests are stripped for the target name; the digest is still used for the sync (the target is then pushed by digest, not tag).
- `--platform=<os/arch>` filters the synced architecture via `image-syncer --os/--arch` (single arch). When omitted it defaults to `linux/amd64`; copying a whole multi-arch index can include OCI attestation/empty manifests (`application/vnd.oci.empty.v1+json`) that Aliyun ACR rejects. The flag must precede the image token and never changes the target name.

## Push-target naming (do not break)
Target: `$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/<prefix><image>:<tag>` (always includes a tag; `:latest` is added when the source has none).

- Single namespace: everything is pushed under `ALIYUN_NAME_SPACE`. (Aliyun ACR personal edition only allows 3 namespaces per account and cannot create them via API, hence this layout.)
- `<prefix>` is the upstream namespace — the first path segment after the registry host — e.g. `docker.getcollate.io/openmetadata/ingestion:2.1.0` → `openmetadata_ingestion:2.1.0`.
- Registry host detection: a first segment containing `.` or `:` (or equal to `localhost`) is treated as the registry and stripped.
- `<prefix>` is omitted when it equals the image name (e.g. `certbot/certbot` → `certbot`) or is `library` (e.g. `library/nginx` → `nginx`).
- No platform prefix is added to the target name. Listing the same image under two different `--platform` values therefore collides and is rejected by pass 1.
- `a/b/c/d` → prefix `a`, image `d` → `a_d` (middle segments are dropped).
- Each image is synced with `image-syncer` (`--auth`/`--images`), one at a time, passing `--os/--arch` when the line has `--platform`.

Keep edits to `docker.yaml` minimal and preserve the two-pass logic (target-collision detection, then sync/record).
