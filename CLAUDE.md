# Git workflow rules

- **Never push or open a PR directly into `main`.** Flow is: `feature/*` or `fix/*` -> PR into `develop` -> after merge, PR `develop` -> `main`.
- Feature branches are cut from `develop` (not from `main` or another feature branch).
- Never push to `main` or `develop` directly, never force-push them. Only through pull requests.
- Never merge PRs without an explicit request from the user.
- This repo uses submodules (`backend`, `frontend`): commit and push inside each submodule first, then bump the pointers in the root repo, on the same branch name.
- Do not commit `scripts/dg-*` (OTP/SSH helpers) unless asked.
