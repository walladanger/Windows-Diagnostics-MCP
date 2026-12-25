# REPAIR_HISTORY — Windows-Diagnostics-MCP (append-only)

## R-01 · 2026-12-25 · Integrate unmerged Critical security fixes

- **Source:** prior agent branch `claude/security-fixes-s1-s3` (7633f6b fix + 3abe86f ci), co-authored Claude Opus 5.5, session claude.ai/code/session_011a2h24BGDTYCQjXMA3FXpn. Never merged.
- **Action:** cherry-picked onto main as 77fa3d6 + 714144f on `eng/security-ci-2026-12-25`; clean (disjoint from main's workflow commits); authorship preserved.
- **Verification:** 10/10 tests on Windows incl. real PowerShell round-trips: old escaping proven injectable, new base64 scheme proven inert.

## R-02 · 2026-12-25 · Bound OpenCode child output (F-05)

- `MAX_OPENCODE_OUTPUT_BYTES = 1 MiB` per stream in runOpencode, same guard pattern as runPowerShell; regression test drives a 4 MiB/stream child. Commit ef13241; tests 11/11.

## R-03 · 2026-12-25 · Remove broken template workflows (F-06)

- Removed webpack.yml + npm-publish-github-packages.yml (guaranteed-fail, guarded nothing). Separate commit for clean revert; rationale in CI_CD_STATUS.md.

## R-04 · 2026-12-25 · Enforce per-chunk cap in runOpencode output guard (R-02 follow-up)

- **Found by CI:** PR #2 run 51842550886 failed test 11 — `stdout must be bounded near the cap, got 4194304`. The R-02 guard checked the accumulated length *before* appending but never truncated an oversized chunk; when the pipe delivered the child's 4 MiB write as one `data` event (GitHub Actions runner), the whole chunk bypassed the cap. Local runs passed only because the pipe chunked into ≤64 KiB pieces.
- **Fix:** `appendCapped()` truncates each chunk to the remaining room (cut at a UTF-8 character boundary), so the bound holds regardless of chunking. Adds a truncation marker on close so callers know output was cut.
- **Verification:** 11/11 tests pass locally; bound now deterministic for any chunk size.
