# AGENTS.md

## What this repo is
A GitHub Actions-only tool that mirrors Docker images from upstream registries into an Aliyun private registry. There is no application code, package manager, build, test, or lint step. The two files that matter are:

- `images.txt` — the input list (the only file normally edited).
- `.github/workflows/docker.yaml` — the entire implementation (bash inside a GitHub Actions job).

`README.md` and `doc/` are Chinese usage docs/screenshots; they describe behavior, but the workflow is the source of truth.

## How changes ship
- Workflow runs on `push` to `main` and `workflow_dispatch` only; other branches do not trigger it.
- Editing `images.txt` and pushing to `main` is the normal way to publish images. There is no local build or test command to run.
- Requires four repo secrets: `ALIYUN_REGISTRY`, `ALIYUN_NAME_SPACE`, `ALIYUN_REGISTRY_USER`, `ALIYUN_REGISTRY_PASSWORD`.
- To verify a change, either push to `main`/dispatch the `Docker` workflow, or replicate the bash loop locally with `docker` and the same env vars. Do not claim success without an Action run or an actual pull/push.

## images.txt rules
Each non-blank, non-comment line is passed verbatim to `docker pull`, then retagged and pushed.

- Comments: line whose first non-space char is `#`. Keep old images commented out rather than deleting them.
- Format: `[--platform=<os/arch>] <registry>/<namespace>/<image>:<tag>`
- No inline comments after an active image. The script takes the **last whitespace-separated token** as the image reference (`awk '{print $NF}'`), so a trailing comment becomes the image name.
- Custom registries are supported (Docker Hub, gcr.io, ghcr.io, k8s.gcr.io, etc.). Tags default to `latest` if omitted.
- `@sha256:` digests are stripped before naming/pushing.
- The `--platform` flag must precede the image token.

## Push-target naming (do not break)
Target: `$ALIYUN_REGISTRY/$ALIYUN_NAME_SPACE/[platform_][namespace_]image:tag`

- Platform prefix: `linux/arm64` → `linux_arm64_` (slashes replaced with `_`).
- Namespace prefix is added **only** when the same bare image name appears under different namespaces in `images.txt` (e.g. `xhofe/alist` vs `xiaoyaliu/alist`), producing `xhofe_alist`.
- Images are pulled, tagged, pushed, then `docker rmi`'d per line to control disk usage; the job also runs `easimon/maximize-build-space` first.

Keep edits to `docker.yaml` minimal and preserve the two-pass logic (duplicate-name detection, then pull/push).
