# Verification — portfolio sample 1.0.0

| Gate | Actual evidence |
|---|---|
| 1. Static source verification | The FX manifest references 11 present Lua modules; original source and package allowlist reviewed. Lua CMake toolchain built on Linux; actionlint accepted the dedicated workflow. Two PowerShell scripts parsed and 11 installer fixture assertions passed on Linux PowerShell. |
| 2. Lua syntax verification | Official Lua 5.4.9 source SHA-256 verified. All 19 Lua files, including test and spawn helper sources, passed luac parsing. |
| 3. Automated core tests | 70 passed, 0 failed on the real Lua model. This covers competing requests, token/revision handling, bounded expiration/recovery, recipient loss, stale identity and restart/reset policy. |
| 4. Mocked runtime adapters | 15 server and 14 client cases passed, 0 failed. Tests execute the actual integration logic with controlled native shims; they do not prove physical replication. |
| 5. Actual FiveM runtime | Pending. A configured licensed FXServer and native GTA V/FiveM client were not available for verification. The supplied optional launcher was exercised only with synthetic install fixtures, not a FiveM process. |
| 6. Actual two-client multiplayer | Pending. No independent pair of FiveM clients was available. Visuals, timing/offset calibration, attachment physics and network ownership migration are not verified. |
| 7. Standalone GitHub Actions | [Windows/Linux run](https://github.com/KamilChmi/wizzard-physical-interaction/actions/runs/50603582363): 99/99 Lua cases per OS, 19 Lua files parsed, and the synthetic PowerShell installer checks passed. This does not launch FXServer or FiveM. |
| Historical portfolio CI | [Historical Windows/Linux run](https://github.com/KamilChmi/KamilChmi/actions/runs/48812869540). Hosted runs cover portable Lua tests and synthetic installer fixtures, not FiveM. See [the standalone workflow](../.github/workflows/wizzard-physical-interaction.yml) for the current configuration. |
| 8. Owner LIVE | No accepted FiveM run, screenshots, clips or measured native performance are supplied. |

The local Linux recheck used official Lua 5.4.9 and PowerShell 7.5.13. The mocked platform test also checks that the operation refuses to approve loading if the adapter cannot read valid velocity. OneSync observations are not authoritative proof of a streamed entity’s native motion or attachment transform. Reproduce the Lua tests locally or see the hosted logs and JUnit report.

## Recruitment relevance

The tests show one winner for a contested case, a stale callback that cannot complete a replacement operation, and recovery that rejects a mismatched handle. Native acceptance still needs two real clients to observe the same case during cart loading and recipient disconnect.
