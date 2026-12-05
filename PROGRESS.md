# Progress

## 2026-12-05 (session 1)

### Done

- Decoded GitHub PAT, authenticated `gh` CLI as `ancientcatz`.
- Verified admin access on `cestrenium/curio`; repo was empty.
- Installed latest `gh` (v2.106.1) to `/home/z/.local/bin`.
- Configured git author/committer: `Líng Yì <ancientcatz@proton.me>`.
- Cloned repo to `/home/z/my-project/work/curio`.
- Created `feat/curio-builder` and orphan `docs/sessions`.
- Loaded `human-writing-azzar` skill; reviewed its `ai-tells.md` and
  `standards.md`. No em dashes, no rule-of-three, no marketing filler.
- Dispatched research agent. Findings in RESEARCH.md.

### Done (continued)

- Wrote `config/curio.conf`, `config/makepkg.conf`.
- Wrote `builder/curio-builder` and `builder/lib/{common,discover,
  pkgbuild,build,repo,publish}.sh`. All pass `bash -n`.
- Verified locally: `curio-builder list` finds the package;
  `curio-builder check` passes; PKGBUILD metadata extraction works.
- Placed attached `arm-none-eabi-binutils` PKGBUILD at
  `packages/arm-none-eabi-binutils/PKGBUILD`.
- Wrote four workflows: `validate.yml`, `build.yml`, `test.yml`,
  `publish.yml`. All pass YAML parse.
- Wrote `README.md` and `docs/{architecture,builder-cli,
  pkgbuild-conventions,adding-packages,r2-publishing,troubleshooting}.md`.
- Pushed `feat/curio-builder` (5 commits).
- Configured R2 GitHub Actions variables (`R2_ACCOUNT_ID`, `R2_BUCKET`,
  `R2_ENDPOINT`, `R2_PUBLIC_URL`) and secrets (`R2_API_TOKEN`,
  `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`) via `gh`.
- Discovered the PAT cannot change the default branch (lacks
  Administration write). The orphan `docs/sessions` branch is default
  because it was pushed before `main` had any commits.
- Mirrored workflow files to `docs/sessions/.github/workflows/` with a
  README explaining why. This registered the workflows with GitHub
  Actions.
- Triggered `validate` (run 47478095994): success.
- Triggered `build` (run 47478110891): in progress.

### In progress

- (nothing)

### Done (final)

- Build workflow green (run 47482412990): `arm-none-eabi-binutils`
  built inside `termux/termux-docker-pacman`, `.pkg.tar.xz` artifact
  uploaded.
- Test workflow green (same run): `repo-add` generated `curio.db.tar.gz`
  and `curio.files.tar.gz`; pacman synced, searched, queried, installed,
  and the binaries (`arm-none-eabi-as`, `-ld`, `-objcopy`) work.
- Publish workflow green (run 47482910797): package archive, files db,
  and package db uploaded to R2 under `curio/x86_64/`; public URL
  returns the db tarball with 1 package entry.
- Public URL verified manually: HTTP 200 for `curio.db.tar.gz`,
  `curio.files.tar.gz`, and the `.pkg.tar.xz` package archive.
- Full failure history and root causes documented in TEST-RESULTS.md.

## Outstanding

See TODO.md.
