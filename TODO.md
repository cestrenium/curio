# TODO

Open items, ordered by dependency.

## Implementation

- [ ] Write `config/curio.conf` (repo name, arches, R2 endpoints).
- [ ] Write `builder/curio-builder` and `builder/lib/*.sh`.
- [ ] Copy attached `arm-none-eabi-binutils` PKGBUILD to
      `packages/arm-none-eabi-binutils/PKGBUILD`.
- [ ] Write `.github/workflows/validate.yml`.
- [ ] Write `.github/workflows/build.yml` using
      `termux/termux-docker-pacman`.
- [ ] Write `.github/workflows/test.yml` (clean pacman env, repo sync,
      search, install).
- [ ] Write `.github/workflows/publish.yml` (R2 sync + public URL
      verification).
- [ ] Write `README.md`, `docs/*.md`.

## Configuration

- [ ] `gh variable set R2_ACCOUNT_ID`, `R2_BUCKET`, `R2_ENDPOINT`,
      `R2_PUBLIC_URL` on `cestrenium/curio`.
- [ ] `gh secret set R2_API_TOKEN`, `R2_ACCESS_KEY_ID`,
      `R2_SECRET_ACCESS_KEY` on `cestrenium/curio`.

## Verification

- [ ] First validate run green.
- [ ] First build run green; package archive present in artifacts.
- [ ] First test run green; pacman sync, search, install all pass from
      a clean job.
- [ ] First publish run green; `curl` against public URL returns the
      `.db.tar.gz`.

## Deferred

- [ ] OCI builder image (D10).
- [ ] GPG signing (D6).
- [ ] Multi-package matrix (currently one package).
