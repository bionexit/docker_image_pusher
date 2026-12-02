# AGENTS.md

## What this repo is
A GitHub Actions-only tool that mirrors Docker images from upstream registries into an Aliyun private registry. There is no application code, package manager, build, test, or lint step. The two files that matter are:

- `images.txt` — the input list (the only file normally edited).
- `.github/workflows/docker.yaml` — the entire implementation (bash inside a GitHub Actions job).

`README.md` and `doc/` are Chinese usage docs/screenshots; they describe behavior, but the workflow is the source of truth.

## How changes ship
- Workflow runs on `push` to `main` and `workflow_dispatch` only; other branches do not trigger it.
- Editing `images.txt` and pushing to `main` is the normal way to publish images. There is no local build or test command to run.
- After a successful run the workflow appends/updates each line's final target name and auto-commits `images.txt` back to the branch with `[skip ci]` (needs `permissions: contents: write`).
- Requires four repo secrets: `ALIYUN_REGISTRY`, `ALIYUN_NAME_SPACE`, `ALIYUN_REGISTRY_USER`, `ALIYUN_REGISTRY_PASSWORD`.
- To verify a change, either push to `main`/dispatch the `Docker` workflow, or replicate the bash loop locally with `docker` and the same env vars. Do not claim success without an Action run or an actual pull/push.

## images.txt rules
Each non-blank, non-comment line is an image spec; the workflow pulls it, retags, pushes, then writes the final target name back onto the line.

- Comments: line whose first non-space char is `#`. Keep old images commented out rather than deleting them.
- Format: `[--platform=<os/arch>] <image> [<recorded-target>]`
  - `<image>` is the **first non-flag token**; it is what gets passed to `docker pull`.
  - `<recorded-target>` is an optional **second non-flag token** the workflow appends/updates after a successful push (e.g. `openmetadata_ingestion:2.1.0`). It is ignored for pull/naming and only kept as a record.
  - More than two non-flag tokens is a parse error.
- Custom registries are supported (Docker Hub, gcr.io, ghcr.io, k8s.gcr.io, etc.). Tags default to `latest` if omitted.
- `@sha256:` digests are stripped for the target name; the digest is still used for the pull.
- The `--platform` flag must precede the image token and only affects the pull architecture; it does not change the target name.

## Push-target naming (do not break)
Target: `$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/<prefix><image>:<tag>`

- Single namespace: everything is pushed under `ALIYUN_NAME_SPACE`. (Aliyun ACR personal edition only allows 3 namespaces per account and cannot create them via API, hence this layout.)
- `<prefix>` is the upstream namespace — the first path segment after the registry host — e.g. `docker.getcollate.io/openmetadata/ingestion:2.1.0` → `openmetadata_ingestion:2.1.0`.
- Registry host detection: a first segment containing `.` or `:` (or equal to `localhost`) is treated as the registry and stripped.
- `<prefix>` is omitted when it equals the image name (e.g. `certbot/certbot` → `certbot`) or is `library` (e.g. `library/nginx` → `nginx`).
- No platform prefix is added to the target name.
- `a/b/c/d` → prefix `a`, image `d` → `a_d` (middle segments are dropped).
- Images are pulled, tagged, pushed, then `docker rmi`'d per line to control disk usage; the job also runs `easimon/maximize-build-space` first.

Keep edits to `docker.yaml` minimal and preserve the two-pass logic (target-collision detection, then pull/push/record).
