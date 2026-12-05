# Architecture

## Components

    curio/
    ├── README.md
    ├── LICENSE
    ├── packages/<pkg>/PKGBUILD         # one PKGBUILD per package
    ├── builder/
    │   ├── curio-builder               # main CLI, bash
    │   └── lib/
    │       ├── common.sh               # logging, paths, color
    │       ├── discover.sh             # find packages/*
    │       ├── pkgbuild.sh             # source & validate PKGBUILD
    │       ├── build.sh                # makepkg wrapper
    │       ├── repo.sh                 # repo-add wrapper
    │       └── publish.sh              # R2 sync via aws-cli
    ├── config/
    │   ├── curio.conf                  # repo name, arches, R2 endpoints
    │   └── makepkg.$arch.conf          # per-arch makepkg overrides
    ├── .github/workflows/
    │   ├── validate.yml
    │   ├── build.yml
    │   ├── test.yml
    │   └── publish.yml
    └── docs/
        ├── architecture.md
        ├── builder-cli.md
        ├── pkgbuild-conventions.md
        ├── adding-packages.md
        ├── r2-publishing.md
        └── troubleshooting.md

## Builder

`curio-builder` is a bash script. Bash is chosen over Python because
PKGBUILDs are bash, makepkg is bash, and repo-add is bash. A Python
wrapper would only exec bash underneath. The builder never re-implements
makepkg logic: it discovers packages, sources their PKGBUILDs to read
metadata, then hands off to `makepkg` for the actual build.

### CLI surface

    curio-builder list                       # list discovered packages
    curio-builder check [pkg]                # validate PKGBUILD(s)
    curio-builder build <pkg> [-- check]     # build one package
    curio-builder build-all [-- check]       # build all packages
    curio-builder clean [pkg]                # remove build artifacts
    curio-builder repo [arch]                # generate repo databases
    curio-builder publish [arch]             # sync packages + db to R2
    curio-builder --help

### Build pipeline (per package)

1. Source the PKGBUILD in a clean environment.
2. Read `pkgname`, `pkgver`, `pkgrel`, `arch`, `depends`, `makedepends`.
3. Install makedepends with `pacman -S --needed --noconfirm`.
4. Run `makepkg --syncdeps --noconfirm --skippgpcheck -f` with
   `PKGDEST`, `LOGDEST`, `PACKAGER`, `CARCH` set.
5. Collect every `*.pkg.tar.*` produced under `PKGDEST`.
6. On failure: keep logs under `LOGDEST`, exit non-zero.

### Repository database generation

For each arch with at least one package archive:

1. Create `$REPODEST/$arch/`.
2. Copy or hardlink package archives into `$REPODEST/$arch/`.
3. `repo-add $REPODEST/$arch/$repo.db.tar.gz <pkgs...>` produces both
   `.db.tar.gz` and `.files.tar.gz`.
4. Symlink `$repo.db -> $repo.db.tar.gz` and
   `$repo.files -> $repo.files.tar.gz` for clients that fetch the bare
   form.

## GitHub Actions

Four workflows, each triggered manually via `workflow_dispatch`. The
build workflow also fires on push to `feat/curio-builder` when
`packages/` or `builder/` change. The validate workflow fires on pull
requests to the same paths. Publishing never runs automatically; it
requires manual dispatch after a successful integration test.

Workflows pass data between jobs via workflow artifacts (`.tar.gz` of
`PKGDEST` and `REPODEST`).

## R2 layout

Object keys under the `curio-alpha` bucket:

    curio/<arch>/<pkg>-<ver>-<rel>-<arch>.pkg.tar.zst
    curio/<arch>/<pkg>-<ver>-<rel>-<arch>.pkg.tar.zst.sig   (if signed)
    curio/<arch>/curio.db.tar.gz
    curio/<arch>/curio.db.tar.gz.sig                          (if signed)
    curio/<arch>/curio.files.tar.gz
    curio/<arch>/curio.files.tar.gz.sig                       (if signed)

Client configuration:

    [curio]
    Server = https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev/$repo/$arch
    SigLevel = Optional

`SigLevel = Optional` for the development bucket because the dev repo is
not GPG-signed. Production will switch to `Required DatabaseOptional`
with a published repo key.

## Consistency on publish

R2 has no atomic multi-key upload. To avoid exposing a database that
references packages not yet uploaded, publishing uploads in this order:

1. All package archives.
2. `.files.tar.gz` (clients use this for `-F`/`-Qo` lookups; the main
   install path does not need it).
3. `.db.tar.gz` (the database pacman actually consults).

If any step fails before the `.db` upload, the public repo continues to
reflect the previous state. A re-run of `publish` is idempotent because
`aws s3 cp` overwrites keys with identical content.
