# posh-flasher contributor guidance

Read [README.md](README.md) for product warnings, supported environments and the safe mock test entry point. Preserve the existing safety boundaries and Windows PowerShell 5.1 coverage.

<!-- BEGIN SHARED IMPLEMENTATION RULE -->
## Implementation rule

Before planning or changing code, confirm the need and trace the callers and data. Choose a solution in this order: existing repository code, standard library or platform features, installed dependencies, then a small complete implementation. Justify each new dependency, abstraction or option with a current requirement. Remove obsolete code when the contract permits it. Preserve security, accessibility, validation, error handling, correctness and effective tests.
<!-- END SHARED IMPLEMENTATION RULE -->

## Tests and review

- Use mocked hardware and scratch data for automated tests. Give each test or flow its own mutable state, streams, files and environment. Reuse immutable fixture metadata only within a validated snapshot or isolated worker. A longer-lived cache must detect changed, replaced, missing and invalid inputs.
- Before adding an assertion, find its existing owner and compare input, boundary and observable result. When retiring an assertion, map it to retained coverage and update links from every affected requirement and gate. Preserve negative cases and safety checks.
- Run `python3 scripts/plan_preflight.py --all` from the repository root. On Windows PowerShell 5.1, run the PSScriptAnalyzer and test steps in `.github/workflows/ci.yml` with the repository settings. The README documents the stock mock harness command. Run any other checks required by the change or active plan.
- Record `git rev-parse HEAD`, `git status --short` and the exact diff or untracked paths tested. A passing check on another revision is not evidence for the candidate. Report missing, skipped, neutral and failed checks separately; a skipped check is not a pass. Compare hosted job results to the exact candidate before accepting them.
- Use the local `review` skill for a fresh read-only review when a plan requires one. Provide its requirements, fixed snapshot, scope and evidence; retain review decisions and identify unresolved findings and skipped checks.
