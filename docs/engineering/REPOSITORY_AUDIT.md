# REPOSITORY_AUDIT — Windows-Diagnostics-MCP

Audited 2026-12-25 01:15 -0500 · Agent: Unsloth Studio lead session

## Baseline

| Item | State |
|---|---|
| Remote | https://github.com/walladanger/Windows-Diagnostics-MCP.git — **PUBLIC** (anonymous API 200) |
| Working tree | clean; `main` @ **51335c1** after `git fetch` (anonymous fetch works — repo is PUBLIC) |
| Uncommitted work | none |
| Branch events during audit | `claude/security-fixes-s1-s3` was **merged as PR #1** (51335c1) between clone and fetch — Critical security fixes (F-01..F-04) + ci.yml are now on main. This branch now carries the remaining unique work: output-cap fix, broken-workflow removal, records. |
| Stack | zero-dependency Node ≥ 20 ESM MCP server; tests via `node --test` |
| CI (main, pre-cleanup) | codeql, dependency-review, codacy, summary, webpack, npm-publish. **No workflow ran the test suite** until the security branch's ci.yml was integrated. |

## Findings

| ID | Severity | Finding | Status |
|---|---|---|---|
| F-01 | **Critical** | `quotePowerShell` ASCII-only escaping → PowerShell smart-quote (U+2018–U+201B) injection → arbitrary PowerShell via `title_contains`/`name`/`automation_id`/window titles. Proven by test against real PowerShell. | FIXED & MERGED (PR #1, 51335c1) |
| F-02 | High | `opencode_run` (runs an agent that self-approves tool calls) and `task_cancel` ungated & unaudited | FIXED & MERGED (PR #1) |
| F-03 | Medium | `opencode_run` message starting with `-` → argv option injection | FIXED & MERGED (PR #1) |
| F-04 | Medium | task lookup `store.tasks[id]` resolves prototype keys (`__proto__`, `toString`) | FIXED & MERGED (PR #1) |
| F-05 | Medium | `runOpencode` unbounded stdout/stderr accumulation → memory exhaustion | FIXED (1 MiB/stream cap + test, ef13241) |
| F-06 | Blocking | `webpack.yml` guaranteed-fail; `npm-publish-github-packages.yml` guaranteed-fail (`private:true`) | REMOVED on this branch. **Remote evidence:** Actions run 51694360273 "NodeJS with Webpack" = failure on main 2026-12-25 |
| F-07 | Preventative | No test-running CI on main (pre-PR#1); no AGENTS.md/records | ci.yml MERGED via PR #1 (run: CI=success on main); records added on this branch |
| F-08 | Info | codacy.yml fails: **Upload SARIF step failed** (run 51694360014) — no CODACY_PROJECT_TOKEN → CLI produces no results.sarif. summary.yml needs GitHub Models enabled | FLAGGED for owner with exact fix (kept, not silently removed) |
| F-09 | Blocking (external) | B-01: no GitHub auth on host → **push/PR writes blocked**; reads/fetch work for PUBLIC repos (used this session: PR/run status, fetch). starship (PRIVATE) remains fully blind. | PARTIAL BLOCK |
| F-10 | Info | Repo visibility resolved: Windows-Diagnostics-MCP, Unsloth, Revline, unsloth-mcp = PUBLIC (API 200); starship-launch-simulation = PRIVATE (404) | Documented |

## Positive security notes (verified by code read)

`shell:false` on all spawns; PowerShell -NoProfile -NonInteractive; 30 s timeouts; 256 KiB output caps (PowerShell path); clipboard byte-capped; UI control types allow-listed; strict argv regexes; `.cmd` shim resolution without shell; audit log 0600 with length-masked args; token-pattern redaction on all outputs; 1 MiB stdio line limit; policy gates fail closed; Windows-only guard.
