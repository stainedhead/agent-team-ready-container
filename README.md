# agent-team-ready-container

Development base image planned for the [agentic-teams](https://github.com/stainedhead/agentic-teams) set. It will supply common language toolchains, development CLIs, package managers and browser automation. The [agentic-team-w-paperclip](https://github.com/stainedhead/agentic-team-w-paperclip) images are the intended first consumers and will continue to own the harnesses and Paperclip.

**Status: first image under development.** The [first-image PRD](specs/261004-first-image-PRD.md), Dockerfile and native `amd64`/`arm64` CI smoke tests are present. Both architectures passed the [latest full CI build](https://github.com/stainedhead/agent-team-ready-container/actions/runs/37220921500), including language, runtime package-install and sandboxed browser checks. No image is published yet. The current Paperclip images still use their own Debian base.

Read [INTENT.md](INTENT.md) for the purpose and scope, then [AGENTS.md](AGENTS.md) for contributor rules.
The status-marked [agent skill draft](https://github.com/stainedhead/agentic-teams/pull/3) in `agentic-teams/skills/agent-team-ready-container.md` documents the candidate tool inventory and runtime installation paths. Skill changes are published through pull requests to the root repository, following the other tool repositories' process.

## Try the first image locally

```bash
docker build -t agent-team-ready-container:dev .
docker run --rm --ipc=host -v "$PWD/tests:/tests:ro" agent-team-ready-container:dev bash /tests/smoke.sh
```

The image starts as UID/GID 1000 in `/workspace`. It has no harness entrypoint. Common project package managers write to that user's workspace or home. For task-specific Debian packages, use `sudo apt-get` inside a disposable task container. Such additions disappear with the container unless the image is rebuilt; do not mount a host Docker socket or credentials into an install-capable task container.

Use Playwright's bundled Chromium for application tests. External-site research requires a separate browser container without agent files or credentials, plus a verified browser sandbox. That deployment path is an open release gate; the installed browser alone does not establish it. See the [PRD](specs/261004-first-image-PRD.md) for the full release criteria.

## Check the research browser sandbox

`config/playwright-seccomp.json` is the [Playwright 1.63.0 Docker profile](https://github.com/microsoft/playwright/blob/v1.63.0/utils/docker/seccomp_profile.json). It permits the user namespace operations Chromium needs for its sandbox. Run a separate, disposable browser container with only the script mounted:

```bash
docker run --rm --init --shm-size=1g --read-only \
  --tmpfs /tmp:rw,nosuid,size=1g \
  --cap-drop=ALL --cap-add=SYS_CHROOT \
  --security-opt=no-new-privileges \
  --security-opt seccomp="$PWD/config/playwright-seccomp.json" \
  -v "$PWD/tests/browser-sandbox.js:/tests/browser-sandbox.js:ro" \
  agent-team-ready-container:dev node /tests/browser-sandbox.js
```

This checks that Playwright launches with `chromiumSandbox: true` and that a renderer enters a separate Linux user namespace. It does not establish an isolated research service: the harness deployment must launch that service without the agent workspace or credentials and restrict its network access. The AWS deployment check remains open.

## CI, publishing and the weekly hygiene build

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs one pipeline for every build:

| Trigger | What happens |
|---|---|
| Pull request | Lint (hadolint, shellcheck, actionlint), native `amd64` and `arm64` builds, the three smoke tests and the vulnerability gate. Nothing is published. |
| Push to `main` | The same gates, then the tested image is published to `ghcr.io/stainedhead/agent-team-ready-container`. |
| Weekly (Mondays 04:17 UTC) | Hygiene build: resolves the newest digest of `mcr.microsoft.com/devcontainers/cpp:3-trixie`, rebuilds without layer cache so Debian packages and downloads are fetched fresh, runs every gate and publishes only if all pass. |
| Manual (`workflow_dispatch`) | Runs the hygiene build on demand; publishing can be switched off. |

The vulnerability gate uses Trivy and fails on fixable `CRITICAL` findings. Fixable `HIGH` findings are listed in the run summary. Accepted exceptions go in [`.trivyignore`](.trivyignore) with a reason and a review date.

Each published image carries the tags `latest`, `sha-<commit>` and `<YYYYMMDD>`; a hygiene rebuild of an unchanged commit moves those tags, so pin consumers to the digest shown in the run summary. Each image has BuildKit provenance and SBOM attestations, plus a GitHub build-provenance attestation you can check with `gh attestation verify oci://ghcr.io/stainedhead/agent-team-ready-container@<digest> --repo stainedhead/agent-team-ready-container`. Publishing uses the workflow's short-lived `GITHUB_TOKEN`; no stored secret is involved.

When a hygiene build uses a newer base than the Dockerfile's `ARG BASE_IMAGE` pin, the run summary shows both. Update the pin in a pull request to record it.

## License

The Dockerfile, tests and documentation in this repository are [MIT licensed](LICENSE). The base image and tools it installs retain their own licenses; review those terms before redistributing a built image. The copied Playwright seccomp profile is attributed in [config/NOTICE.md](config/NOTICE.md).
