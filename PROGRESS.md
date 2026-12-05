# Progress

## 2026-12-05 (session 4)

### Branch refactoring

- Renamed `feat/curio-builder` to `alpha` (local + remote).
- Merged `feat/curio-builder-image` into `alpha` (Dockerfile + image.yml).
- `alpha` is now the staging branch. `main` remains the future production branch.

### Consolidated CI/CD

Replaced four workflow files (build.yml, test.yml, publish.yml,
validate.yml) with a single `ci.yml` containing four jobs:

1. **lint** — runs `curio-builder check` and `scripts/dev/lint.sh`
   which validates PKGBUILDs and checks for duplicate packages
   against our own R2 repos. Only our repos are queried; no external
   repositories. Determines the repo name from the branch (alpha ->
   curio-alpha, main -> curio) and whether publishing should happen.
2. **build** — matrix (x86_64, aarch64) inside the GHCR image. For
   workflow_dispatch with package names, builds only those packages.
3. **test** — integration test per arch. Uses CURIO_REPO_NAME for
   the pacman.conf section name and database filename so it matches
   the branch-specific repo.
4. **publish** — conditional on push or workflow_dispatch to alpha
   or main. Signs databases with GPG, uploads to R2 under the
   branch-specific repo name, verifies the public URL.

Triggers:
- push to alpha or main (paths: packages/**, builder/**, config/**,
  scripts/dev/**, .github/workflows/ci.yml)
- pull_request (same paths; lint + build + test only, no publish)
- workflow_dispatch with `packages` input (space-separated; bumps
  pkgrel, commits, builds, publishes)

Concurrency: cancel in-progress for PRs only.

### New scripts

- `scripts/dev/lint.sh` — PKGBUILD validation + duplicate check
  against our own R2 repos. Downloads the repo database and flags
  packages that already exist with the same version+pkgrel.
- `scripts/dev/bump-pkgrel.sh` — increments pkgrel in a PKGBUILD
  and regenerates .SRCINFO.

### Branch-based repo routing

| Branch | Repo name on R2 | R2 key prefix |
|--------|----------------|---------------|
| alpha  | curio-alpha    | curio-alpha/  |
| main   | curio          | curio/        |

The repo name is determined in the lint job and passed through
CURIO_REPO_NAME to the test container and the publish step.

### Successful run

Run 47516079243: all six jobs green (lint, build x86_64, build
aarch64, test x86_64, test aarch64, publish). Published to
curio-alpha on R2. All objects return HTTP 200.

### Fixes during this session

1. Renamed feat/curio-builder to alpha.
2. Merged feat/curio-builder-image into alpha.
3. Created ci.yml consolidating all workflows.
4. Added lint.sh with duplicate check against our own repos.
5. Added bump-pkgrel.sh for manual rebuilds.
6. Fixed test-in-container.sh to use CURIO_REPO_NAME for the
   pacman.conf section name (was hardcoded [curio]).
7. Fixed GPG signing glob to use CURIO_REPO_NAME (was hardcoded
   curio.db.tar.gz).
8. Allowed workflow_dispatch on alpha/main to publish (was push-only).
