# Test results

End-to-end pipeline is green as of 2026-12-05 05:16 UTC.

## Successful run chain

| Step     | Run ID       | Conclusion | Workflow file        |
|----------|--------------|------------|----------------------|
| validate | 47478095994  | success    | validate.yml         |
| build    | 47482412990  | success    | build.yml (build job)|
| test     | 47482412990  | success    | test.yml (called)    |
| publish  | 47482910797  | success    | publish.yml          |

Public artifacts:

- Workflow run: https://github.com/cestrenium/curio/actions/runs/47482412990
- Publish run:  https://github.com/cestrenium/curio/actions/runs/47482910797

## Build job (47482412990)

- Container: `termux/termux-docker-pacman:latest` on `ubuntu-24.04`.
- Preinstalled: `llvm`, `binutils` via `pacman -Syu --noconfirm`.
- Package built: `arm-none-eabi-binutils-2.47-0-x86_64.pkg.tar.xz`
  (2120356 bytes, xz compression).
- makedepends installed via makepkg `--syncdeps`:
  `clang make bison flex file binutils bsdtar`.
- Artifact `build-output` uploaded: 4.4 MB zip containing the
  `.pkg.tar.xz` and the build logs.

## Test job (47482412990)

Inside a fresh `termux/termux-docker-pacman` container, starting from
a pacman state that had never seen the curio repository:

1. `pacman -Syu --noconfirm bsdtar xz-utils` (xz-utils provides
   liblzma; libarchive in Termux is not linked against libzstd, so
   `.pkg.tar.xz` is used instead of `.pkg.tar.zst`).
2. `curio-builder repo x86_64` staged the package and ran `repo-add`,
   producing `curio.db.tar.gz` and `curio.files.tar.gz` (plus bare
   `.db` and `.files` symlinks).
3. Registered `[curio]` in `$PREFIX/etc/pacman.conf` with
   `Server = file:///work/repo/$arch` and `SigLevel = Optional`.
4. `pacman -Sy` synchronized the curio repository.
5. `pacman -Ss arm-none-eabi-binutils` found the package.
6. `pacman -Si arm-none-eabi-binutils` printed repo metadata.
7. `pacman -S --noconfirm --overwrite "*" arm-none-eabi-binutils`
   installed it.
8. `arm-none-eabi-as --version`, `arm-none-eabi-ld --version`, and
   `arm-none-eabi-objcopy --version` all produced output (binaries
   functional).
9. `pacman -Q arm-none-eabi-binutils` confirmed the install.

The `repo-metadata` artifact was uploaded for the publish workflow.

## Publish job (47482910797)

On `ubuntu-24.04` (no Docker needed for publishing):

1. Downloaded the `repo-metadata` artifact from build run 47482412990.
2. Set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION=auto`
   from GitHub secrets, and `CURIO_R2_*` from GitHub variables.
3. `curio-builder publish` uploaded, per arch (only x86_64 populated):
   - Package archive first: `curio/x86_64/<pkg>.pkg.tar.xz`
   - Then `curio.files.tar.gz`
   - Then `curio.db.tar.gz` (last, for consistency).
4. Verification step fetched the public URL and confirmed the db
   tarball contains at least one package entry. Output:
   `package entries in db: 1`.

## Public URL verification (manual, post-publish)

```
$ curl -sS -o /tmp/curio.db.tar.gz -w '%{http_code}' \
    https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev/curio/x86_64/curio.db.tar.gz
200
$ file /tmp/curio.db.tar.gz
gzip compressed data, from Unix, original size modulo 2^32 10240
$ tar tzf /tmp/curio.db.tar.gz
arm-none-eabi-binutils-2.47-0/
arm-none-eabi-binutils-2.47-0/desc
```

The package archive and `curio.files.tar.gz` also return HTTP 200.

## Client configuration that works against the published repo

```ini
[curio]
Server = https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev/$repo/$arch
SigLevel = Optional
```

`$repo` expands to `curio` (the section name). `$arch` expands to the
client `Architecture` value (`x86_64` on x86_64 Termux).

## Failure history (for context)

Eleven build attempts failed before the pipeline went green. Summary
of the root causes, in order:

1. `#!/usr/bin/env bash` shebang does not resolve inside Termux
   (no `/usr/bin/env` in the container's `$PREFIX`-only filesystem).
   Fixed by invoking the builder as `bash ./builder/curio-builder ...`
   inside the container, and again later by extracting the inside-
   container logic into `scripts/dev/build-in-container.sh` /
   `scripts/dev/test-in-container.sh`.
2. An apostrophe in a YAML comment (`container's`) broke out of a
   single-quoted `bash -lc '...'` string and caused a parse error
   on the runner side. Fixed by extracting the script into a file.
3. `github.event.run_id` is not a valid context; the test workflow
   received `NaN` as the run id and `download-artifact` returned 404.
   Fixed by using `github.run_id`.
4. `bsdtar: command not found` in the test container. The base image
   does not ship bsdtar. Fixed by `pacman -Syu bsdtar ...`.
5. `bsdtar: Child process exited with status 254` / `70` when reading
   `.pkg.tar.zst` archives. Termux `libarchive` is not linked against
   `libzstd` at build time, and the external-zstd fallback is
   unreliable. Fixed by switching `CURIO_PKGEXT` to `.pkg.tar.xz`,
   which libarchive handles via internal lzma.
6. `error: target not found: xz`. The Termux package providing
   liblzma is `xz-utils`, not `xz`. Fixed by installing `xz-utils`.
7. `arch: unbound variable` in the `pacman.conf` Server line. Bash
   with `set -u` aborted on `$arch` (intended literal for pacman).
   Fixed by single-quoting the line.

All seven root causes are addressed in the current `feat/curio-builder`
HEAD.
