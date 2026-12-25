# SECURITY_AUDIT — Windows-Diagnostics-MCP

2026-12-25 · Full read of index.mjs (516 lines) + redact.mjs; findings F-01..F-05 in REPOSITORY_AUDIT.md.

## Vulnerability detail (F-01, the Critical)

main's `quotePowerShell(value)` produced `'escaped'` escaping only ASCII `'`. PowerShell also treats U+2018/2019/201A/201B/201C/201D/201E as quote characters, so a value with a smart quote bypasses escaping and executes arbitrary PowerShell inside `runPowerShell` — reachable from MCP args `title_contains`, `name`, `automation_id` (window_focus, ui_find, ui_invoke) whenever the matching policy env var is enabled. Fix (on branch): base64-encode every interpolated value. Test suite proves the old scheme injectable and the new scheme inert against **real** PowerShell (5.1 and 7).

## Credential/secret review

No hardcoded credentials; token-pattern scan clean. redact.mjs masks Bearer/Basic/gh*/github_pat_/sk-/xox* patterns. Audit log stores lengths, not values (test-verified). No network listener (stdio only); README correctly warns against exposing the server.

## Residual risks / recommendations

1. `OPENCODE_CWD` defaults to `process.cwd()` — pin it in the example client config (deployment hygiene).
2. Timeout kill in runOpencode doesn't await child exit before rejecting (minor).
3. CodeQL/dependency-review will cover JS automatically on this public repo once the branch is pushed (B-01).
