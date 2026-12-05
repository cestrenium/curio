# Workflow files on this branch

This directory contains copies of the GitHub Actions workflow files from
`feat/curio-builder`. They exist here only to register the workflows
with GitHub Actions.

## Why

GitHub Actions only registers workflows that exist on the default
branch. The default branch of this repository is `docs/sessions`
because the orphan branch was pushed before `main` had any commits,
and the development PAT cannot change the default branch (it lacks
Administration write permission).

Push-triggered workflows (`on: push`) on `feat/curio-builder` will
fire once the same workflow file exists on this default branch.

## Maintenance

When updating a workflow on `feat/curio-builder`, mirror the change
here:

```
git checkout feat/curio-builder
# edit .github/workflows/build.yml
git commit
git checkout docs/sessions
git checkout feat/curio-builder -- .github/workflows/build.yml
git commit -m "mirror workflow file for Actions registration"
git push
```

Once `main` is bootstrapped with workflow files and made the default
branch, this mirror directory is removed from `docs/sessions`.
