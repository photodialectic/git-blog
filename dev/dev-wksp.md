---
title: Dev Workspace
date: 2026-12-24
weight: 1
description: A single Docker base image with my dev workspace baked in.
tags: [docker, tooling]
---

# Dev Workspace

[dev-wksp](https://github.com/photodialectic/dev-wksp) is the Docker base image
I use for my micro VMs. Instead of configuring a machine every time I spin one
up, the whole workspace ships in one image: same shell, same toolchains, same
dotfiles, no drift between environments.

## What's in it

- **Toolchains** — Node.js, Go, tmux (built from source), and hadolint, each
  checksum-verified and built for both amd64 and arm64.
- **Global packages** — TypeScript, ESLint, Prettier, pnpm, yarn, and friends
  pinned in `package.json`; Python tools (ipython, black, ruff) live in an
  isolated venv.
- **The usual suspects** — git, gh, docker + compose, ripgrep, fzf, fd, bat,
  direnv, zsh, shellcheck, jq, and vim.
- **A working login shell** — shell snippets and a git-aware prompt via
  `/etc/profile.d`, plus the
  [`~/tilde`](https://github.com/photodialectic/tilde) dotfiles installed with
  vim-plug.
- **pi** — the
  [Pi coding agent harness](https://github.com/earendil-works/pi-coding-agent)
  is installed globally, so agent-driven sessions work without setup.

Under the hood it's `debian:bookworm-slim`, and it runs as root since the
MicroVM console already does.

## Pull it

```bash
docker pull ghcr.io/photodialectic/dev-wksp:latest
```

## How it builds

Every push to `main` triggers a GitHub Actions workflow that builds the image
and publishes it to the GitHub Container Registry. The flow:

- **QEMU + Buildx** set up cross-compilation so one job produces both
  `linux/amd64` and `linux/arm64` images.
- **`docker/login-action`** authenticates to `ghcr.io` as `github.actor` using
  the built-in `GITHUB_TOKEN`, with `packages: write` permission scoped to the
  repo.
- **`docker/metadata-action`** derives the tags and labels. On `main` it tags
  `latest` (and `short-sha` plus the branch name); pull requests get their own
  `pr` and branch tags but never push.
- **`docker/build-push-action`** builds from the `Dockerfile` and pushes,
  caching layers in GitHub Actions cache (`type=gha`) so rebuilds reuse
  unchanged layers.

Pull requests run the same build without the push step, so CI exercises the full
image before it merges.

## Keeping it current

The `Makefile` wraps build, push, and every pinned-version upgrade. `make help`
shows all targets and the current pins at a glance.

```bash
make upgrade          # dry-run: show what would update
make upgrade APPLY=1  # write the updates
make push             # multi-arch build + push
```

Upgrades cover Node, Go, tmux, hadolint, the npm globals, and the Python tools,
and they default to a dry run so nothing changes until I say so.
