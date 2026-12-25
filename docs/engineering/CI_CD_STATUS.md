# CI_CD_STATUS — Windows-Diagnostics-MCP

## Workflows after cleanup (branch eng/security-ci-2026-12-25)

| Workflow | Verdict | Rationale |
|---|---|---|
| ci.yml (from security branch) | **KEEP — core gate** | `npm test` on windows-latest with BOTH PowerShell 5.1 and 7 round-trips + ubuntu; least privilege; 10-min timeouts |
| codeql.yml | KEEP | Public repo → free CodeQL; JS analysis fits an injection-prone codebase |
| dependency-review.yml | KEEP | PR-time vulnerable-dependency gate |
| codacy.yml | KEEP (conditional) | Needs `CODACY_PROJECT_TOKEN` to be meaningful. Owner: configure or remove |
| summary.yml | KEEP (conditional) | actions/ai-inference needs GitHub Models enabled; **else fails on every new issue**. Owner: enable or remove |
| webpack.yml | **REMOVED** | `npx webpack` with no webpack/config/dependency → guaranteed failure on every push/PR; tested nothing |
| npm-publish-github-packages.yml | **REMOVED** | `npm publish` on `private:true` → guaranteed failure on release; nothing guarded |

Removals recoverable from main history (8f9332d and ancestors). Nothing weakened: no test disabled, no check suppressed.

## Remote run history (READ via anonymous API — repo is PUBLIC; verified 2026-12-25 01:45 -0500)

| Workflow | Latest run on main | Verdict |
|---|---|---|
| CI (test gate, from PR #1) | completed/**success** | healthy — confirms ci.yml works on real runners |
| CodeQL Advanced | completed/**success** | healthy |
| NodeJS with Webpack | completed/**failure** (run 51694360273) | confirms F-06 — removed on this branch |
| Codacy Security Scan | completed/**failure** (run 51694360014, step "Upload SARIF results file") | root cause: no CODACY_PROJECT_TOKEN → CLI emits no results.sarif → upload fails. Owner fix: add the secret (Codacy → project → token) or remove the workflow |
| summary.yml | no runs (no issues opened) | latent: will fail per-issue unless GitHub Models is enabled |

Note: PR #1 merge and these runs postdate the local clone; `git fetch` (anonymous, public repo) brought main to 51335c1 and this branch was rebuilt on top of it.
