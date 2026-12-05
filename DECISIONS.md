# Design decisions

## D1. Builder language: bash

PKGBUILDs are bash. `makepkg`, `repo-add`, `repo-remove` are bash. A
Python or Go wrapper would just exec bash underneath and add a
translation layer. The builder is bash and stays small.

## D2. No reimplementation of makepkg

The builder sources PKGBUILDs only to read metadata (pkgname, arch,
depends, makedepends). It then delegates to `makepkg` for the actual
build. We do not parse or interpret prepare()/build()/package()
ourselves. This is the same posture as `aurutils`, `repoctl`, and
Chaotic-AUR's deploy layer.

## D3. No build.sh format

The task explicitly forbids introducing `build.sh` as an alternative
package format. We honor that. Every package is a single PKGBUILD.

## D4. Layout: `<repo>/<arch>/` not `<arch>/`

The task example shows `Server = .../$arch`. We use `$repo/$arch`
instead because:

- One bucket can host multiple repos (`curio`, later `curio-extra`).
- It matches the termux-pacman convention (`main/$arch`, `gpkg/$arch`).
- The client config is one character longer; clarity wins.

Documented in README and docs/r2-publishing.md.

## D5. Database compression: .tar.gz

termux-pacman uses `.tar.gz` for low-CPU decompression on Android
devices. We match. `makepkg` itself produces `.pkg.tar.zst` for the
packages (smaller, modern).

## D6. No GPG signing in the development repo

GPG signing would require a repo key, key distribution, and per-package
`.sig` files. The development bucket is temporary and will be purged.
We sign nothing during development and set `SigLevel = Optional` in the
sample client config. Production will introduce signing as a separate
step that does not change the builder or the layout.

## D7. Publishing via aws-cli, not rclone

Both work. aws-cli is the canonical S3 client, is what
`termux-pacman/aws-cli-action` wraps, and is what the upstream
Cloudflare R2 docs use as the primary example. It is already installed
in `termux/termux-docker-pacman` (via `pacman -S aws-cli`). rclone is
added complexity for no gain at this scale.

## D8. Order of R2 uploads: packages, then .files, then .db

If we upload `.db` first, pacman clients may resolve packages that do
not yet exist on the public URL. Uploading packages first, then
`.files`, then `.db` last guarantees the database never references
missing objects.

## D9. Manual publish only

`publish.yml` triggers only on `workflow_dispatch`. Auto-publishing
on every push to `feat/curio-builder` would push unreviewed packages to
a public URL during development. After the system is stable and we move
to production credentials, this decision is revisited.

## D10. OCI image: deferred

Section 9 of the task makes the OCI image optional. We defer it. The
Docker image `termux/termux-docker-pacman` already provides a clean
build environment. Publishing our own image would duplicate that
without a concrete benefit during development. If local development
turns out to need a single `docker run` entrypoint, we revisit.

## D11. Architecture matrix

`aarch64`, `arm`, `x86_64`, `i686`. Matches Termux's four targets and
the termux-pacman matrix. The initial test package
(`arm-none-eabi-binutils`) declares all four.

## D12. Branch model

- `main`: only merged, reviewed work. Empty for now.
- `feat/curio-builder`: implementation.
- `docs/sessions`: orphan branch with these notes, currently the
  default branch (see D13).

No commits to `main` until the system is end-to-end functional and the
task owner signs off.

## D13. Default branch is docs/sessions

The PAT provided for this task lacks Administration write permission,
so the default branch cannot be changed via `gh repo edit`. The orphan
`docs/sessions` branch became default because it was pushed before
`main` had any commits.

Consequence: GitHub Actions only registers workflows that exist on the
default branch. The workflow files are mirrored to
`docs/sessions/.github/workflows/` solely for registration. The
canonical copies live on `feat/curio-builder`. A README in that mirror
directory explains the maintenance procedure.

Once `main` is bootstrapped with workflow files and made the default
branch (by someone with Administration write, or via the GitHub web
UI), the mirror is removed from `docs/sessions` and this decision is
revisited.

## D14. Triggering workflows

Push events on `feat/curio-builder` fire the workflows once the same
files exist on the default branch (`docs/sessions`). Push triggers
also require the path filter to match (changes under `packages/`,
`builder/`, `config/`, or the workflow files themselves).

For manual runs, `gh workflow run <file> --ref feat/curio-builder` is
used. `workflow_dispatch` and `workflow_call` only work after the
workflow file is registered on the default branch.
