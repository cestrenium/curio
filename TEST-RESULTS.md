# Test results — all four arches, cross-compilation, GHCR image

End-to-end pipeline is green for all four Termux architectures as of
2026-12-05 10:10 UTC. arm and i686 are cross-compiled from x86_64
without QEMU.

## Successful run chain

| Step     | Run ID       | Conclusion | Notes                              |
|----------|--------------|------------|------------------------------------|
| build    | 47507268812  | success    | x86_64 + aarch64 native, arm + i686 cross |
| test     | 47507268812  | success    | native: full install; cross: structural |
| publish  | 47507843888  | success    | all four arches + pubkey to R2     |
| image    | 47504186818  | success    | GHCR image with ndk-sysroot, pacman -Scc |

## Architecture matrix

| Arch    | Method         | Runner            | Test type     |
|---------|----------------|-------------------|---------------|
| x86_64  | native         | ubuntu-24.04      | full install  |
| aarch64 | native         | ubuntu-24.04-arm  | full install  |
| arm     | cross-compiled | ubuntu-24.04      | structural    |
| i686    | cross-compiled | ubuntu-24.04      | structural    |

Cross-compilation uses clang --target=<triple> without QEMU. The
target arch's ndk-sysroot is downloaded and extracted at build time
by scripts/dev/setup-cross.sh.

## R2 verification

All four arches return HTTP 200 for db.tar.gz, db.tar.gz.sig,
files.tar.gz, and the package archive. The pubkey is published at
curio/curio-dev.pub.asc. Each database contains 1 package entry
(arm-none-eabi-binutils-2.47-1).

## GHCR image

ghcr.io/cestrenium/curio-builder:latest
- Multi-arch: linux/amd64 + linux/arm64
- Based on termux/termux-docker-pacman:latest
- Preinstalled: clang, make, cmake, ninja, pkg-config, binutils,
  autoconf, automake, libtool, bison, flex, gperf, file, bsdtar,
  zstd, ccache, ndk-sysroot
- Cache cleaned with pacman -Scc --noconfirm

## Fixes applied during this session

1. Switched workflows from termux/termux-docker-pacman:latest to
   ghcr.io/cestrenium/curio-builder:latest.
2. Added packages: read permission and docker/login-action to build
   and test workflows for GHCR authentication.
3. Chowned GPG key files to uid 1000:1000 for container access.
4. Added secrets: inherit to the reusable test workflow call.
5. Used sudo tee to write the pubkey after workspace chown.
6. Modified repo.sh to only sign the database if the private key is
   actually in the gpg keyring (skip signing in the test container
   which only has the public key).
7. Created scripts/dev/setup-cross.sh for cross-compilation setup.
8. Updated Dockerfile to clean cache with pacman -Scc and add
   ndk-sysroot.
9. Added arm and i686 as cross-compilation targets in the build
   matrix.
10. Split test into native (full install) and cross (structural only)
    paths.
