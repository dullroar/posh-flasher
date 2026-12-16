---
gist: "Read me when: you need the proof that the full test level of this repository is declared and fresh."
---

# Declaration of the full level

runner-commit: 866c80f162ca8697a345dbeb5933a33c8434e8ce
validator: ok
full-level: passed
verdict: fresh

## Commands in `test-levels.toml`

| Command | Time |
| --- | --- |
| `python3 scripts/plan_preflight.py --all` | 0.1 s |
| `python3 tests/test_plan_preflight.py` | 0.5 s |

`timeout_minutes` is 10, the minimum.

## CI only (in `ci_only`)

- `Test-Write-LinuxUsb.ps1` and PSScriptAnalyzer need Windows PowerShell 5.1. They run only in the hosted `test` job.

## Skipped checks

- Check: `Test-Write-LinuxUsb.ps1` on Linux `pwsh`.
- Reason: it fails at line 71 with "A parameter cannot be found that matches parameter name 'Stream'". The script targets Windows PowerShell 5.1.
- Remaining risk: the local full level does not run the PowerShell tests.
- Next check: the hosted `test` job, or a Windows PowerShell 5.1 run.

## Evidence

- Candidate commit: `2fcc6c0dc5d9a264239370b26e96d8b0f5f86159`, which adds `test-levels.toml`.
- `python3 -I <runner>/lib/levels.py validate test-levels.toml` printed `levels: ok`.
- `python3 -I <runner>/lib/checkpoint.py check . test-levels <scratch>/rt/test-levels <head> --level full` ended with `CHECK PASSED`.
- `python3 -I <runner>/lib/evidence.py status . test-levels <scratch>/rt/test-levels` printed `verdict fresh`.
