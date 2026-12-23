# Contributing to SwapGPA

## The one rule: everything goes through a pull request

Never push directly to the default branch (`main`, or `dev` where a repo uses it).
Our GitHub plan can't enforce this technically, so we enforce it as a team.

## Workflow

1. **Pull the latest default branch** before starting work.
2. **Create a branch** named `type/short-description`:
   - `feat/` new feature · `fix/` bug fix · `chore/` tooling, deps, config
   - `docs/` documentation · `refactor/` restructuring with no behaviour change
   - e.g. `feat/vendor-payouts`, `fix/login-redirect`
3. **Commit small, focused changes** with clear messages, e.g. `fix: handle empty cart at checkout`.
4. **Open a pull request** and fill in the template. Link the issue it closes (`Closes #123`).
5. **Get at least one approving review** from a teammate before merging. Don't approve your own PR.
6. **Squash and merge.** The PR title becomes the commit on the default branch, so make it descriptive. The branch is deleted automatically.

## Reviews

- Reviewers aim to respond within one working day.
- Be specific and kind. Suggest, don't demand. Explain the *why*.
- Authors: respond to every comment, either with a change or a reason.

## Secrets

Never commit API keys, passwords, `.env` files or service-account JSON.
Use the repo's or org's **Settings → Secrets and variables**. If a secret is committed by mistake,
tell a project lead immediately: it must be rotated, not just deleted from the code.

## Dependencies

Dependabot opens PRs for vulnerable dependencies. Treat them like any other PR:
check that CI passes, review, then merge promptly.
