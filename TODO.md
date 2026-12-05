# TODO

Open items, ordered by dependency.

## Implementation

All implementation items for the initial end-to-end pipeline are done.
The system builds, tests, publishes, and serves a real package through
pacman against the public R2 URL.

## Configuration

- [x] `gh variable set R2_ACCOUNT_ID`, `R2_BUCKET`, `R2_ENDPOINT`,
      `R2_PUBLIC_URL` on `cestrenium/curio`.
- [x] `gh secret set R2_API_TOKEN`, `R2_ACCESS_KEY_ID`,
      `R2_SECRET_ACCESS_KEY` on `cestrenium/curio`.

## Verification

- [x] First validate run green (47478095994).
- [x] First build run green; package archive present in artifacts
      (47482412990).
- [x] First test run green; pacman sync, search, install all pass from
      a clean job (47482412990).
- [x] First publish run green; `curl` against public URL returns the
      `.db.tar.gz` with at least one entry (47482910797).

## Deferred

- [ ] OCI builder image (D10). The `termux/termux-docker-pacman` image
      already provides a clean build environment; an OCI image under
      `ghcr.io/cestrenium/curio-builder` would duplicate it. Revisit
      if local development needs a single `docker run` entrypoint.
- [ ] GPG signing (D6). The dev repo is unsigned (`SigLevel = Optional`).
      Production will introduce a published repo key, per-package
      detached signatures, and `SigLevel = Required DatabaseOptional`
      in the client config.
- [ ] Multi-architecture matrix. Only `x86_64` is built today. The
      PKGBUILD declares `aarch64 arm i686` as well; supporting them
      requires either arm64 GHA runners or QEMU emulation inside the
      x86_64 runner.
- [ ] Move default branch to `main` once `main` has the implementation
      merged. Removes the workflow-file mirror on `docs/sessions`.
- [ ] Production R2 setup: custom domain with cache rules (long TTL
      on package archives, no-cache on metadata).
