# Test results — multi-arch + GPG signing + builder image

End-to-end pipeline is green for both native architectures as of
2026-12-05 08:52 UTC.

## Successful run chain

| Step     | Run ID       | Conclusion | Notes                              |
|----------|--------------|------------|------------------------------------|
| validate | (push)       | success    | curio-builder check                |
| build    | 47499682534  | success    | x86_64 + aarch64, both native      |
| test     | 47499682534  | success    | pacman sync/search/install per arch|
| publish  | 47501251212  | success    | R2 sync, signed dbs, pubkey upload |
| image    | 47500037639  | success    | GHCR multi-arch manifest           |

## Build (47499682534)

- Matrix: x86_64 on ubuntu-24.04, aarch64 on ubuntu-24.04-arm.
- Both native; no QEMU.
- Package: arm-none-eabi-binutils-2.47-1, .pkg.tar.xz, GPG-signed.
- Artifacts: build-output-x86_64 (2.1 MB), build-output-aarch64 (1.9 MB).

## Test (47499682534)

Per arch, in a fresh termux-docker-pacman container:
1. Install bsdtar + xz-utils.
2. Import pubkey via pacman-key --add / --lsign-key.
3. curio-builder repo generates curio.db.tar.gz + curio.files.tar.gz.
4. Register [curio] with SigLevel = Required DatabaseOptional.
5. pacman -Sy, -Ss, -Si, -S all succeed.
6. arm-none-eabi-as/ld/objcopy --version all produce output.
7. pacman -Q confirms install.

## Publish (47501251212)

On ubuntu-24.04 (no Docker):
1. Download repo-metadata-aarch64 + repo-metadata-x86_64 artifacts.
2. Assemble into repo/<arch>/ tree.
3. Write curio-dev.pub.asc from CURIO_GPG_PUBKEY secret.
4. Import GPG private key from CURIO_GPG_KEY secret.
5. Sign each arch's curio.db.tar.gz and curio.files.tar.gz with
   gpg --detach-sign --local-user 16644DAA03DD07BC.
6. Upload to R2: packages, .sig files, .files.tar.gz, .sig, .db.tar.gz,
   .sig, pubkey.
7. Verify public URL: all HTTP 200.

## R2 verification (manual)

```
aarch64:
  db.tar.gz:     HTTP 200
  db.tar.gz.sig: HTTP 200
  files.tar.gz:  HTTP 200
  pkg.tar.xz:    HTTP 200
x86_64:
  db.tar.gz:     HTTP 200
  db.tar.gz.sig: HTTP 200
  files.tar.gz:  HTTP 200
  pkg.tar.xz:    HTTP 200
pubkey:
  pub.asc:       HTTP 200
```

Both databases contain 1 package entry (arm-none-eabi-binutils-2.47-1).

## GHCR image (47500037639)

- Image: ghcr.io/cestrenium/curio-builder:latest
- Tags: :latest + :dc3f215 (per-commit SHA)
- Digest: sha256:9e0dc76a042d7636c809f3602b11eb1db9a276615a2293e3d98e1baf0cdbb133
- Platforms: linux/amd64 + linux/arm64 (multi-arch manifest)
- Base: termux/termux-docker-pacman:latest
- Added packages: clang, make, cmake, ninja, pkg-config, binutils,
  autoconf, automake, libtool, bison, flex, gperf, file, bsdtar,
  zstd, ccache

## Fixes applied during this session

1. Dropped arm and i686 from the workflow matrix (QEMU too slow for
   large C codebases like binutils).
2. Switched aarch64 to native ubuntu-24.04-arm runner.
3. Generated dev GPG key (Curio Dev, 2048-bit RSA,
   16644DAA03DD07BC) and stored in GitHub secrets CURIO_GPG_KEY
   (private) and CURIO_GPG_PUBKEY (public). Key ID in variable
   CURIO_GPG_KEY_ID.
4. makepkg --sign produces per-package .sig files during build.
5. Database signing moved to the publish step (where the private key
   is available) since the test step only has the public key.
6. Pubkey written from secret in publish.yml, decoupling from the
   test artifact structure.
7. Fixed publish assembly path: artifacts contain <arch>/ directly,
   not repo/<arch>/.
8. Fixed test staging: keys are at build/keys/, not build/output/keys/.
9. Created feat/curio-builder-image branch with Dockerfile extending
   termux/termux-docker-pacman and a GHCR build workflow.
10. Added .SRCINFO, .nvchecker.toml, REUSE.toml, and LICENSES/ to
    the arm-none-eabi-binutils package, adapted from the Arch Linux
    packaging repository.
11. Removed the nproc cap in the PKGBUILD; bumped pkgrel to 1.
