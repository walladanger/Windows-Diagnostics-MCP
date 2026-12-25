# WORK_QUEUE — Windows-Diagnostics-MCP

- [x] W-01 Audit; integrate unmerged Critical security fixes (cherry-picks onto `eng/security-ci-2026-12-25`)
- [x] W-02 Fix unbounded OpenCode output accumulation + regression test (11/11 pass)
- [x] W-03 Remove broken template workflows; document keep/conditional verdicts
- [x] W-04 AGENTS.md + docs/engineering records
- [~] W-05 Push + PR (BLOCKED B-01). Draft title: "Security: close PowerShell quote injection, gate opencode_run/task_cancel, bound output; CI hygiene". Body per §12 template; note it supersedes claude/security-fixes-s1-s3.
- [ ] W-06 After push: verify ci/codeql/dependency-review green; owner decides codacy (token) & summary (Models)
- [ ] W-07 After merge: retire stale origin/claude/security-fixes-s1-s3 (owner's call)
- [ ] W-08 Optional follow-ups: pin OPENCODE_CWD in example config; await child exit after timeout kill
