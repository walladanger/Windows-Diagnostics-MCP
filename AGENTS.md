# AGENTS.md — Windows-Diagnostics-MCP (AgentLink Windows MCP)

## Directory Information

- **Repository:** walladanger/Windows-Diagnostics-MCP (GitHub, PUBLIC)
- **Local path:** `D:\GitHub\Windows-Diagnostics-MCP` (active worktree: `D:\GitHub\copilot-worktrees\wsm-eng`)
- **Purpose:** Local stdio MCP server for policy-gated Windows desktop controls (window list/focus, clipboard, UI Automation) plus OpenCode task tools. Zero npm dependencies; Node ≥ 20; ES modules.
- **Architecture:** single server `index.mjs` (JSON-RPC over stdio, tool definitions, PowerShell/UIAutomation exec with `shell:false`, policy gates via `AGENTLINK_MCP_ALLOW_*` env vars, JSONL audit log with redacted args), `redact.mjs` (secret-pattern redaction), `index.test.mjs` (node --test, includes real PowerShell round-trip injection tests), `opencode.mcp.example.json` (safe defaults).
- **Testing commands:** `npm test` (= `node --test index.test.mjs`). `PWSH_PATH` chooses the PowerShell used by round-trip tests (falls back pwsh → powershell.exe).
- **Known risks:**
  - `quotePowerShell` on `main` (pre-77fa3d6) was injectable via PowerShell smart quotes (U+2018–U+201B) — fixed on `eng/security-ci-2026-12-25`; never reintroduce ASCII-only escaping.
  - Any new tool interpolating user data into PowerShell MUST pass values through base64 (`quotePowerShell`), never quoted-string escaping.
  - Windows tool policy gates fail closed; keep `readOnlyHint`/`destructiveHint` annotations truthful.
  - Audit log at `~/.agentlink/opencode-mcp-audit.jsonl` (mode 0600); values length-masked — keep it that way.
- **Directory rules:** no new npm dependencies without a decision note; server must run from a bare clone (`node index.mjs`); every security-relevant change needs a regression test in `index.test.mjs`.

## Agent Work Record

Append-only; never overwrite other agents' entries.

---

### ARS-20261225-002 — Security-fix integration, CI hygiene, output-cap repair, records

- **Agent:** Unsloth Studio lead agent (this session) · **Date:** 2026-12-25 01:15–01:35 -0500 · **Host:** DESKTOP-TTH7BLV (Win 11 26300, Node 26.10, PS 5.1 + pwsh 7.7.1)
- **Repo/branch:** Windows-Diagnostics-MCP; worktree branch `eng/security-ci-2026-12-25` (main 8f9332d + cherry-picks)
- **Severity:** Critical (unmerged security fixes) + Blocking (broken CI templates)
- **Problem 1:** `origin/claude/security-fixes-s1-s3` (prior Claude session, co-authored Claude Opus 5.5) held verified Critical fixes never merged: PowerShell smart-quote injection in `quotePowerShell` (`title_contains`/`name`/`automation_id`/window titles → arbitrary PowerShell), ungated `opencode_run`/`task_cancel`, argv option-injection via leading `-`, `__proto__` task-store lookup.
- **Action:** cherry-picked both commits onto current main (clean); 10/10 tests pass on Windows incl. real PowerShell 5.1 + 7.7 round-trip injection proofs. **Update 01:45:** anonymous `git fetch` revealed PR #1 merged these into main (51335c1) — branch rebuilt on the new main; cherry-picks superseded, remaining unique work = output cap + workflow removal + docs.
- **Problem 2 (found independently):** `runOpencode` accumulated child stdout/stderr unbounded (`stdout += d`) vs `runPowerShell`'s 256 KiB cap → memory-exhaustion vector. **Fix:** 1 MiB per-stream cap + regression test (11/11 pass). Commit ef13241.
- **Problem 3:** six template workflows bulk-added to main; `webpack.yml` (npx webpack — no webpack/config/dep → guaranteed fail) and `npm-publish-github-packages.yml` (`private:true` → guaranteed fail) removed. Kept ci.yml, codeql.yml, dependency-review.yml; flagged codacy.yml (needs token) + summary.yml (needs GitHub Models) for owner. **Remote evidence (anonymous API):** webpack run = FAILURE, codacy run = FAILURE at "Upload SARIF" (missing token → no results.sarif), CI = success, CodeQL = success — predictions confirmed.
- **Tests:** 11/11 PASS (Windows; both PowerShell generations exercised).
- **Security checks:** full read of index.mjs/redact.mjs; token scan clean; no credentials in repo; audit masking verified by tests.
- **Remaining risks:** push/PR blocked (B-01 GitHub auth absent host-wide); remote CI unverifiable; stale origin branch left untouched.
- **Rollback:** branch additive; removed workflows recoverable from main history.
- **Status:** COMPLETE locally; push pending auth.
- **Next action:** push branch, open PR (draft in docs/engineering/WORK_QUEUE.md W-05), verify CI.
