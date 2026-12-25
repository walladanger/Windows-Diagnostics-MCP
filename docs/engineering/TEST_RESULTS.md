# TEST_RESULTS — Windows-Diagnostics-MCP

All runs 2026-12-25, DESKTOP-TTH7BLV (PS 5.1.26100 + pwsh 7.7.1 → round-trip tests exercised real PowerShell).

| Suite | Command | Result |
|---|---|---|
| Integrated branch (pre-my-fix) | `node --test index.test.mjs` | 10/10 PASS |
| + memory-cap fix | `node --test index.test.mjs` | **11/11 PASS** |
| Injection proof (old scheme) | "PowerShell treats Unicode quotes as quotes, so ASCII-only escaping is injectable" | PASS (real PS) |
| Injection proof (new scheme) | "quotePowerShell round-trips Unicode-quote injection payloads as literal text" | PASS (real PS, 1.4 s) |
| stdio/MCP protocol smoke | inside suite (initialize, tools/call, error paths) | PASS |
| Linux leg | — | deferred to ci.yml ubuntu job after push |

Windows-specific runtime verification: yes (native OS). Linux: CI.
