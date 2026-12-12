# Verification

Comparison: baseline `bba6adbe6a9c604be3384bc053010a264c4aac7a`; frozen implementation `d83536ec591351d483deec671e456f91bbaec8ba`. The implementation is a measured no-change decision: product, test, analyzer settings and workflow code are unchanged. [Assertion map](assertions.md) retains all owners; [reuse evidence](reuse.md) explains distinct safety boundaries. Documentation and plan records changed.

## Coverage and conditions

The stock Windows PowerShell 5.1 test script runs direct assertions, not a test framework with individually runnable IDs or skip reporting. It counts 90 passes and stops on failure. The harness source is identical between the two revisions. The assertion map records the preserved boundaries. Both sides use synthetic ISO files and mocked devices. Supplemental Linux Python discovery runs the same 12 named unittest cases. See [baseline](baseline.md) for case and subtest inventory. Plan preflight scans active plans and therefore its inputs differ as plan records evolve; it is run for each side, not treated as byte-identical test data. Analyzer runs with the same settings and PSScriptAnalyzer 1.25.0 on both sides; recursive scan input includes changed documentation and plan paths.

The scratch off-by-one `Copy-Exact` return mutation failed the retained `copy byte count` assertion with `expected 2503, got 2504`, exit 1; original passed. This demonstrates sensitivity for that assertion, not all failure paths. No physical device operation, elevation, user data, live release or deployment was used. Release and manual hardware paths were preserved without execution. Coverage instrumentation was not measured.

## Matched local measurements

Each pair ran on the same WSL Linux and Windows PowerShell 5.1.26100.10248 environment with the same local analyzer package, after warmup. Each side passed preflight, all 12 supplemental Python tests, analyzer with zero findings and all 90 mock assertions. Linux test IDs matched across sides. A separate scratch Python result collector reported 23 successful subtests, zero failed subtests and zero skips for each side; this is supplemental to the timed runs.

| Pair | Baseline total seconds | Candidate total seconds |
| --- | ---: | ---: |
| 1 | 4.66 | 4.50 |
| 2 | 4.89 | 4.76 |
| 3 | 5.20 | 5.56 |
| Median | 4.89 | 4.76 |
| Range | 4.66–5.20 | 4.50–5.56 |

The observed spreads are 0.54 and 1.06 seconds respectively. Three samples do not establish a speed change; the executable test and workflow code is identical. Startup and local conditions contribute to variability, and changed plan/document inputs make this a matched configuration rather than identical whole-tree input. No local measurement predicts hosted timing. Raw `pair-N-side.log` and IDs are in execution scratch.


## Hosted implementation candidate

[PR #11](https://github.com/dullroar/posh-flasher/pull/11) had base `bba6adbe6a9c604be3384bc053010a264c4aac7a`, implementation head `d83536ec591351d483deec671e456f91bbaec8ba` and synthetic candidate `b1fe0e26e5b61bec777626ab94bc78b9734dbc33`. The candidate had the recorded base and head parents and its tree matched the head tree.

- `.github/workflows/ci.yml` attempt 1 completed with `plan-preflight` (success), `test` (success). [Actions run](https://github.com/dullroar/posh-flasher/actions/runs/49038230169)

The archive update requires an independent exact-head run before merge. The PR keeps that final hosted result and merge record.

Both jobs checked out `b1fe0e26e5b61bec777626ab94bc78b9734dbc33`. The Windows job completed its static analysis step and reported all 90 mock assertions passing. The Ubuntu job passed plan preflight.
