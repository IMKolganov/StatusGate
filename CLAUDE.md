# Git workflow rules

- **Never push or open a PR directly into `main`.** Flow is: `feature/*` or `fix/*` -> PR into `develop` -> after merge, PR `develop` -> `main`.
- Feature branches are cut from `develop` (not from `main` or another feature branch).
- Never push to `main` or `develop` directly, never force-push them. Only through pull requests.
- Never merge PRs without an explicit request from the user.
- This repo uses submodules (`backend`, `frontend`): commit and push inside each submodule first, then bump the pointers in the root repo, on the same branch name.
- Do not commit `scripts/dg-*` (OTP/SSH helpers) unless asked.

# Versioning

- **Any change that goes to `main` bumps the version, fixes included.** Without a bump a deploy cannot be told apart from the previous one (the public footer and `/health` would show the same number).
- Semver: new feature -> minor (`0.5.3` -> `0.6.0`), fix or small change -> patch (`0.5.3` -> `0.5.4`), breaking change -> major.
- Bump in the submodule that changed, in the same PR as the change:
  - backend: `backend/app/version.py` (`__version__`, shown by `GET /health`);
  - frontend: `frontend/package.json` `version` (shown in the public footer as `vX.Y.Z`).
- If both changed, bump both. Keep them on the same number when a release touches both, so the footer and `/health` match.
- After merging into `develop`, bump the submodule pointers in the root repo before the `develop` -> `main` PR.
