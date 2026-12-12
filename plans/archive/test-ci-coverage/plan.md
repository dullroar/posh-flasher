---
gist: "Read me when: you need to shorten the posh-flasher test gate and preserve coverage."
---

# PowerShell parser, static and safe mock tests

Reduce repeated parsing, fixture construction and equivalent assertions where the measurements support it. Preserve the existing full test and release paths. The [goal](goal.md) specifies what must pass.

## Baseline at 0172de2049b4ed4bc0e7d629123e537c52491fb3

Default branch `main`. These entries come from the tracked tree. Confirm branch protection, exact checks, timings and the complete local inventory in step 01.

- [.github/workflows/ci.yml](../../../.github/workflows/ci.yml) runs on push, pull_request with jobs plan-preflight, test. Entry points include `python3 scripts/plan_preflight.py --all`, `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Write-LinuxUsb.ps1`.

Time `Test-Write-LinuxUsb.ps1` and the Windows PowerShell parser/lint blocks in `.github/workflows/ci.yml`. Compare fixture and AST setup, and validate script inventory once per test run where compatible. Identify repeated selection and path assertions using mocked devices and command executors.

Keep parser, elevation and device-selection boundaries, cancellation and failure handling, Windows PowerShell coverage and any disposable media tests already documented. Run new evidence with mocks or scratch files, without physical USB writes.

## Steps

| Step | Evidence | Depends on |
| --- | --- | --- |
| [01-baseline](steps/01-baseline.md) | Test inventory, timing and candidate duplicate list | None |
| [02-reuse](steps/02-reuse.md) | Assertion map, parser counts and fixture isolation | 01-baseline |
| [03-guidance](steps/03-guidance.md) | Maintenance instructions and review decisions | 02-reuse |
| [04-verify](steps/04-verify.md) | Coverage, workflow parity and full gate results | 03-guidance |

## References

- [Ralph runner efficiency](https://github.com/dullroar/ralph-looper/pull/29) and [template efficiency](https://github.com/dullroar/repo-template/pull/13) show fixture reuse, full discovery and verification on the exact candidate.
- [LOS performance](https://github.com/dullroar/reg-driven-los-poc/pull/12) describes the baseline, assertion map and common gate. `compliance_poc` local commit `94da1e6b6530eb492391865dff952a411560dfc6` is the source prototype for counting parses, protecting mutations and refreshing changed input.
- [Ralph review workflow](https://github.com/dullroar/ralph-looper/pull/28) and [template guidance](https://github.com/dullroar/repo-template/pull/12) describe the implementation order, fresh review, decisions and shortcut log.
