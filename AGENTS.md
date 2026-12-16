# AGENTS.md

Guidance for AI agents working in this repository.

## Branch policy (enforced)

- The default branch (`main` / `master`) is protected. **Never push directly to it.**
- Do all work on a feature branch and open a pull request.
- Never force-push, delete, or rewrite the protected branch.
- Never bypass or disable branch protection, rulesets, or admin enforcement to land a change.
- If a push is rejected by branch protection, push your branch and open a PR instead - do not retry with a bypass.
- Merging a PR (squash / rebase / merge) is the only way changes reach the protected branch.

## General

- Keep changes scoped to the task; never commit secrets, credentials, build output, or local config.
- Run the repository's tests and linters before opening a pull request.
- Leave the working tree clean of unrelated edits.
