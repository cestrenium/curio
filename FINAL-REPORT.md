# Final report — curio custom Termux pacman repository

Date: 2026-12-05
Author: Líng Yì <ancientcatz@proton.me>
Repository: https://github.com/cestrenium/curio
Implementation branch: `feat/curio-builder`
Documentation branch: `docs/sessions` (this one, default branch)

## Summary

A working custom Termux package repository built around standard
PKGBUILD files. The system builds packages with `makepkg` inside
`termux/termux-docker-pacman` on GitHub Actions, generates pacman
repository databases with `repo-add`, publishes to Cloudflare R2, and
serves through a public `r2.dev` URL that pacman clients can register
and consume.

The end-to-end pipeline is green for one package
(`arm-none-eabi-binutils` 2.47) on `x86_64`.

## Architecture

```
packages/<name>/PKGBUILD
        │
        ▼
builder/curio-builder         bash CLI
  ├─ list / check              discovery + metadata validation
  ├─ build / build-all         makedepends install + makepkg
  ├─ clean                     artifact removal
  ├─ repo                      stage + repo-add (.db + .files)
  └─ publish                   aws-cli sync to R2
        │
        ▼
.github/workflows/
  ├─ validate.yml   on PR/push to packages/ or builder/
  ├─ build.yml      docker run termux/termux-docker-pacman
  │                 calls test.yml via workflow_call
  ├─ test.yml       fresh container: repo-add, pacman sync,
  │                 search, info, install, binary check
  └─ publish.yml    workflow_dispatch, downloads repo-metadata,
                    uploads to R2, verifies public URL
        │
        ▼
Cloudflare R2 (curio-alpha bucket)
  curio/<arch>/<pkg>.pkg.tar.xz
  curio/<arch>/curio.db.tar.gz
  curio/<arch>/curio.files.tar.gz
        │
        ▼
Public URL: https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev
```

## Design decisions (non-obvious)

- **Bash builder, not Python.** PKGBUILDs are bash, `makepkg` is bash,
  `repo-add` is bash. A Python wrapper would only exec bash.
- **No reimplementation of makepkg.** The builder sources PKGBUILDs
  only to read metadata (`pkgname`, `arch`, `makedepends`). makepkg
  handles prepare/build/package.
- **Layout `$repo/$arch/`, not `$arch/`.** One bucket can host
  multiple repos. Matches termux-pacman convention.
- **`.tar.gz` for the repo database, `.pkg.tar.xz` for packages.**
  Termux libarchive is not linked against libzstd, so `.pkg.tar.zst`
  is unreliable. xz works through libarchive's internal lzma decoder.
  gzip on the database matches termux-pacman for low-CPU Android
  decompression.
- **No GPG signing in development.** `SigLevel = Optional` in the
  sample client config. Production will introduce a published repo
  key without changing the builder or layout.
- **Publish order: packages, then `.files`, then `.db`.** Keeps the
  public database from referencing packages not yet uploaded.
- **Manual publish only.** No auto-publishing on push.
- **OCI image deferred.** `termux/termux-docker-pacman` already
  provides a clean build environment.

Full decision log: `DECISIONS.md` on this branch.

## Builder CLI

```
curio-builder [--arch ARCH] [--repo-name NAME] [--packages-dir DIR]
              [--pkgdest DIR] [--repodest DIR]
              <command> [args]

Commands:
  list                       List discovered packages.
  check [PKG ...]            Validate PKGBUILD(s).
  build PKG [-- makepkg-args]  Build one package for the host arch.
  build-all                  Build every package whose arch matches.
  clean [PKG]                Remove build artifacts.
  repo [ARCH]                Stage packages, generate repo dbs.
  publish [ARCH]             Sync to R2 and verify the URL.
  help                       Show this help.
```

Inside the `termux/termux-docker-pacman` container the builder is
invoked as `bash ./builder/curio-builder ...` because Termux has no
`/usr/bin/env` (the script's shebang does not resolve). The workflow
files handle this automatically.

Full reference: `docs/builder-cli.md` on `feat/curio-builder`.

## Repository URL and client configuration

Public development URL:

```
https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev/curio/<arch>/
```

`pacman.conf` snippet:

```ini
[curio]
Server = https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev/$repo/$arch
SigLevel = Optional
```

`$repo` expands to `curio` (the section name). `$arch` expands to the
client `Architecture` value (`x86_64` for the x86_64 Termux target).

Then:

```bash
pacman -Sy
pacman -S arm-none-eabi-binutils
```

## GitHub Actions workflow results

| Workflow  | Run ID       | Conclusion | Notes                                |
|-----------|--------------|------------|-----|
| validate  | 47478095994  | success    | `curio-builder check` on host runner. |
| build     | 47482412990  | success    | Docker build + upload `build-output`. |
| test      | 47482412990  | success    | Reusable workflow call from build.   |
| publish   | 47482910797  | success    | R2 sync + public URL verify.         |

Workflow runs: https://github.com/cestrenium/curio/actions

## Package build results

- `arm-none-eabi-binutils-2.47-0-x86_64.pkg.tar.xz`
- Size: 2120356 bytes (xz compression).
- Built inside `termux/termux-docker-pacman:latest` on
  `ubuntu-24.04` GHA runner.
- `pacman -Syu --noconfirm llvm binutils` run before makepkg per task
  requirement.
- makedepends installed via makepkg `--syncdeps`: clang, make, bison,
  flex, file, binutils, bsdtar.

## Pacman integration test results

Inside a fresh `termux/termux-docker-pacman` container that had never
seen the curio repository:

1. `pacman -Syu --noconfirm bsdtar xz-utils` (xz-utils provides
   liblzma for libarchive's internal lzma decoder).
2. `curio-builder repo x86_64` produced `curio.db.tar.gz` (560 bytes)
   and `curio.files.tar.gz`.
3. Registered `[curio]` in `$PREFIX/etc/pacman.conf` with
   `Server = file:///work/repo/$arch`.
4. `pacman -Sy` synchronized the curio repository.
5. `pacman -Ss arm-none-eabi-binutils` found it.
6. `pacman -Si arm-none-eabi-binutils` printed metadata.
7. `pacman -S --noconfirm --overwrite "*" arm-none-eabi-binutils`
   installed it.
8. `arm-none-eabi-as --version`, `arm-none-eabi-ld --version`, and
   `arm-none-eabi-objcopy --version` all ran successfully.
9. `pacman -Q arm-none-eabi-binutils` confirmed the install.

## R2 publishing verification

Manual `curl` after the publish workflow completed:

```
$ curl -sS -o /tmp/curio.db.tar.gz -w '%{http_code}' \
    https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev/curio/x86_64/curio.db.tar.gz
200
$ tar tzf /tmp/curio.db.tar.gz
arm-none-eabi-binutils-2.47-0/
arm-none-eabi-binutils-2.47-0/desc
```

- `curio.db.tar.gz`: HTTP 200, 560 bytes, gzip, 1 package entry.
- `curio.files.tar.gz`: HTTP 200.
- `arm-none-eabi-binutils-2.47-0-x86_64.pkg.tar.xz`: HTTP 200.

## OCI image

Deferred. `termux/termux-docker-pacman` provides a clean build
environment already; an image under `ghcr.io/cestrenium/curio-builder`
would duplicate it without a concrete benefit during development.
Revisit if local development needs a single `docker run` entrypoint.

## Documentation branch

This branch (`docs/sessions`) is an orphan branch holding session
notes, research, architecture decisions, and test results. It is the
repository default branch because the PAT provided for this task
lacks Administration write permission and cannot change the default
branch. The implementation lives on `feat/curio-builder`. Once `main`
is bootstrapped with the implementation and made the default branch,
the workflow-file mirror in `.github/workflows/` on this branch is
removed.

Files on this branch:

- `SESSION.md` — session resume checklist.
- `PROGRESS.md` — what was done, in order.
- `RESEARCH.md` — findings on TUR, termux-pacman/update-db,
  Chaotic-AUR, ALHP, repo-add, makepkg, R2.
- `ARCHITECTURE.md` — component layout, build pipeline, R2 layout,
  workflow chaining.
- `DECISIONS.md` — D1 through D14.
- `TEST-RESULTS.md` — successful run chain and failure history.
- `TODO.md` — open and deferred items.
- `FINAL-REPORT.md` — this file.
- `.github/workflows/` — mirrored workflow files for Actions
  registration (see `.github/workflows/README.md`).
- `scripts/dev/` — mirrored inside-container scripts.

## Remaining limitations and known issues

- **Single architecture.** Only `x86_64` is built and published. The
  PKGBUILD declares `aarch64 arm i686`; supporting them requires arm64
  GHA runners or QEMU emulation.
- **Single package.** `arm-none-eabi-binutils` is the integration
  test case. Adding packages is documented in
  `docs/adding-packages.md`.
- **No GPG signing.** The development repository is unsigned.
  `SigLevel = Optional` in the sample client config. Production will
  introduce a published repo key.
- **Default branch is `docs/sessions`.** Workflow dispatch requires
  `--ref feat/curio-builder`. This goes away once `main` is
  bootstrapped and made default.
- **R2 dev URL has no cache.** The `r2.dev` subdomain is for
  development only and does not honor cache rules. Production should
  move to a custom domain with `Cache-Control` rules: long TTL on
  package archives, `no-cache` on `.db`/`.files`/`.sig`.

## Credential cleanup

The development credentials in the GitHub secrets and referenced in
`docs/r2-publishing.md` on `feat/curio-builder` are temporary. After
development is signed off:

1. Remove `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_API_TOKEN`
   from repository secrets.
2. Remove `R2_ACCOUNT_ID`, `R2_BUCKET`, `R2_ENDPOINT`, `R2_PUBLIC_URL`
   from repository variables if no longer used.
3. Confirm `curio-alpha` bucket can be purged.
4. Rotate or revoke the Cloudflare API token and the R2 access key
   pair currently configured as GitHub secrets. The exact values are
   not reproduced here to avoid committing them; find them in the
   repository secrets UI or in the original task specification.

Do not purge the bucket or revoke credentials without explicit
authorization.
