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

### In progress

- Designing repository structure and builder CLI surface.

### Next

- Write `config/curio.conf`, `builder/curio-builder`, and `builder/lib/*.sh`.
- Place attached `arm-none-eabi-binutils` PKGBUILD under
  `packages/arm-none-eabi-binutils/PKGBUILD`.
- Configure R2 GitHub Actions variables and secrets via `gh`.
- Write four workflows: validate, build, test, publish.
- Push and trigger first validation + build run.

## Outstanding

See TODO.md.
