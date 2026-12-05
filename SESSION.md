# Session notes — curio

This branch (`docs/sessions`) holds development notes, research findings,
architectural decisions, and progress reports for the curio repository.

It is an orphan branch: it shares no history with the implementation
branches and contains only documentation. The implementation lives on
`feat/curio-builder` (and its successors). `main` only receives merged,
reviewed work.

Working identity for all commits:

    Líng Yì <ancientcatz@proton.me>

## Current branch state

| Branch             | Purpose                                |
|--------------------|----------------------------------------|
| `main`             | release branch, no commits yet         |
| `feat/curio-builder` | implementation branch, in progress   |
| `docs/sessions`    | this orphan branch                    |

## Environment

- Build host: GitHub Actions, container `termux/termux-docker-pacman`.
- No local Docker. The sandbox cannot run containers; all package
  building and integration testing happens in CI.
- R2 development bucket: `curio-alpha`, public dev URL
  `https://pub-16e17398c78d4116b7b9c32824128bc9.r2.dev`.
- GitHub variables and secrets configured via `gh` CLI (see DECISIONS.md).

## Resume checklist

If another agent picks this up:

1. `gh auth status` and verify the account is `ancientcatz` with admin on
   `cestrenium/curio`.
2. `git fetch --all` and check both `feat/curio-builder` and `docs/sessions`.
3. Read PROGRESS.md for the last completed step and TODO.md for what is open.
4. Read DECISIONS.md before changing architecture.
5. The latest GitHub Actions run results are in TEST-RESULTS.md.
