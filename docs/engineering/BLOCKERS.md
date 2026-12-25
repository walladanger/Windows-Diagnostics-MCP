# BLOCKERS — Windows-Diagnostics-MCP

## B-01 · GitHub auth absent host-wide (shared with all repos)

Cannot push `eng/security-ci-2026-12-25`, open the PR, or read CI/security-alert state. Resolution: one-time `gh auth login --hostname github.com --git-protocol https --web --scopes repo,workflow` by Warwick. Everything else complete and verified locally; push is one command afterwards. Repo is PUBLIC → CodeQL/dependency-review activate automatically on first PR once pushed.
