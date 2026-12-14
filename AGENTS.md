# Repository rules

## Branches

This repository has exactly two branches, locally and on GitHub: `main` and `dev`.

- Do all development, fixes and improvements on `dev`.
- `main` holds stable code only.
- This repository has no CI. Merge `dev` into `main` only after testing the change locally. Merge by fast-forward, so `main` receives exactly the tested commit.
- Never create another branch, including feature, release or hotfix branches and branches made by tools (for example agent worktrees or dependency bots).
- Never force-push, rewrite published history, move or delete tags, or bypass hooks, branch protection or other security checks.
- Releases, tags and deployments come only from `main` and need the maintainer's explicit approval.
