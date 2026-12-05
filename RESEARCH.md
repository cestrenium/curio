# Research findings

Investigated before implementation. Sources cited inline. No code was
written during research.

## Projects inspected

### termux-user-repository/tur

- Uses `build.sh` with `TERMUX_PKG_*` variables, not `PKGBUILD`.
- Produces `.deb` packages, not pacman packages. It is an APT repo.
- Pattern of interest only: a separate `dists` repository receives
  built artifacts via `repository_dispatch` and generates metadata there.
  We do not need this split because curio is small and one repo can do
  both.

Source: https://github.com/termux-user-repository/tur (readme, repo.json,
`.github/workflows/packages.yml`).

### termux-pacman/glibc-packages

- Real Arch-style PKGBUILDs targeting glibc via CGCT.
- Lives under per-package directories with a single `PKGBUILD` each.
- This is the structural template for curio's `packages/<name>/PKGBUILD`.

Source: https://github.com/termux-pacman/glibc-packages.

### termux-pacman/update-db

- Closest end-to-end blueprint. Builds via `pacman-actions`, signs with
  GPG, generates dbs with `repo-add`, publishes to S3+CloudFront.
- Key commands (quoted from `main.sh`):
  - `repo-add "${repo}.db.tar.gz" "${pkg}"` — one call updates both
    `.db.tar.gz` and `.files.tar.gz`.
  - `aws s3api put-object --bucket "$bucket" --key "${repo}/${arch}/${repo}.${i}" --body "${repo}.${i}.tar.gz" --cache-control 'no-cache, no-store, max-age=0, must-revalidate'`
    for `i in db files json`.
  - Object key drops the `.tar.gz` suffix; pacman resolves bare
    `${repo}.db` against the tarball bytes.

Source: https://github.com/termux-pacman/update-db (`main.sh`,
`.github/workflows/update-db.yml`).

### Chaotic-AUR

- Build engine: systemd-nspawn chroots (not Docker).
- DB generation: `repo-add "${CAUR_DB_NAME}.db.${CAUR_DB_EXT}" "$@"`,
  concurrency guarded by `flock`.
- Optional bumper: `repoctl update -r`.
- Packages signed individually with `gpg --detach-sign --no-armor`.

Source: https://github.com/chaotic-aur/toolbox (`src/lib/database.sh`,
`src/lib/deploy.sh`).

### ALHP

- Static layout: `<repo>-<arch>-<microarch>/os/<arch>/`.
- Both `.db.tar.xz` and `.files.tar.xz` plus `.sig` per file.
- Publishes per-arch `makepkg.conf` files. Useful reference for what
  per-arch overrides look like.

Source: https://alhp.dev (HTTP listing).

## Tooling facts

### repo-add / repo-remove

- `repo-add <path-to-db> <pkg> [<pkg>...]` produces both the package
  database and the files database in one call. Naming: `<name>.db.tar.gz`
  yields `<name>.files.tar.gz` automatically.
- Signatures are optional. `-s` signs the generated database.
- A `.sig` file alongside a package is auto-detected and embedded.
- pacman tries `<repo>.db`, then `<repo>.db.tar.gz`, `.tar.xz`, `.tar.zst`
  in order. Either a bare `.db` symlink or a suffixed key works.

Source: https://man.archlinux.org/man/repo-add.8.

### makepkg

- Honors `PKGDEST`, `SRCDEST`, `SRCPKGDEST`, `LOGDEST`, `BUILDDIR`,
  `PACKAGER`, `CARCH`, `PKGEXT`, `SRCEXT`, `GPGKEY`, `SOURCE_DATE_EPOCH`.
- Default `PKGEXT=.pkg.tar.zst`.

Source: https://man.archlinux.org/man/makepkg.8.

### pacman.conf repository section

```ini
[curio]
Server = https://example.com/$repo/$arch
SigLevel = Required DatabaseOptional
```

`$repo` substitutes the section name. `$arch` substitutes the value of
`Architecture` in `[options]`.

Source: https://man.archlinux.org/man/pacman.conf.5.

## Termux specifics

### termux/termux-docker-pacman

- Built from https://github.com/termux/termux-docker with
  `TERMUX_PACKAGE_MANAGER=pacman`.
- Runs as `USER 1000:1000` (Termux system user).
- `PREFIX=/data/data/com.termux/files/usr`. `PATH=$PREFIX/bin`.
  `HOME=$TERMUX__HOME`. `TMPDIR=$PREFIX/tmp`.
- Pacman config: `$PREFIX/etc/pacman.conf`.
- Arch map: `aarch64` -> `linux/arm64`, `arm` -> `linux/arm/v7`,
  `x86_64` -> `linux/amd64`, `i686` -> `linux/386`.
- Init: `pacman-key --init && pacman-key --populate`.

### Architecture set

`aarch64`, `arm`, `x86_64`, `i686`. Matches the four Termux targets.

## Cloudflare R2

- S3-compatible. Same `aws s3api` / `aws s3` commands work with
  `--endpoint-url https://<ACCOUNT_ID>.r2.cloudflarestorage.com`.
- Path-style addressing is conventional.
- Region: `auto` (required by SDK, ignored by R2).
- Public access via `r2.dev` dev subdomain (no cache, no WAF) or a custom
  domain (production).
- R2 has no CloudFront-style invalidation. Per-object `Cache-Control`
  is the lever; `no-cache, no-store, max-age=0, must-revalidate` on
  metadata, longer TTL on package archives.

Sources:
- https://developers.cloudflare.com/r2/examples/aws/aws-cli/
- https://developers.cloudflare.com/r2/examples/rclone/
- https://developers.cloudflare.com/r2/buckets/public-buckets/

## Decisions derived

See DECISIONS.md.
