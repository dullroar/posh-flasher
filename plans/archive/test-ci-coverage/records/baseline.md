# Baseline: posh-flasher

The measured tree is `bba6adbe6a9c604be3384bc053010a264c4aac7a`. The inventory and repeat measurements use the isolated plan worktree and synthetic fixtures.

## Gates and environments

- `.github/workflows/ci.yml`: `ci` on push and pull_request. `plan-preflight` on `ubuntu-latest`, checkout pinned `11bd71901bbe5b1630ceea73d27597364c9af683` (v4.2.2), `contents: read`, `persist-credentials: false`, then `python3 scripts/plan_preflight.py --all`. `test` on `windows-latest`, checkout `actions/checkout@v4`, Windows PowerShell shell: install unpinned PSScriptAnalyzer at CurrentUser scope, recursively scan `.` with `PSScriptAnalyzerSettings.psd1`, fail on any returned finding, then `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Test-Write-LinuxUsb.ps1`. No separate parser/lint block besides analyzer exists in this workflow. No artifact or deploy step is defined there. The hosted baseline and authenticated branch rules are recorded below.
- Local WSL Ubuntu Python 3.12.3: `python3 scripts/plan_preflight.py --all` passed once, checking `adopt-plan-preflight` and `test-ci-coverage` with zero errors and notes. `python3 -m unittest discover -s tests -v` passed once, 12 cases, 0.351s reported by unittest; this supplemental suite is not called by the workflow. These single observations are not three-repeat timing evidence. Both commands ran from the worktree root.
- Supported product and test runtime is Windows PowerShell 5.1; PowerShell 7 is explicitly unsupported. The Windows mock and analyzer results below use the supported 5.1 edition. No dependency lock or PSScriptAnalyzer version pin is present in the tracked workflow.
- README documents manual disposable USB hardware validation; do not execute it for this baseline. `tools/New-ReleaseManifest.ps1` optionally signs the product in place then hashes five release files and writes `SHA256SUMS`. It is a manual release path, not a defined CI job; it was not run. No publish/deploy invoked.

## Safe harness and test inventory

`Test-Write-LinuxUsb.ps1` has no named test runner or collection mode: it prints a total passed assertion count on success and stops on the first thrown failure. The source sections and named assertions are the stable inventory; no conditional skips are declared. It dot-sources `Write-LinuxUsb.ps1` once, which compiles the interop type definitions on import; the main `Invoke-LinuxUsb` call is guarded by `$MyInvocation.InvocationName -ne '.'`. Static review: prior to integration/selection, mock functions replace disk enumeration and class/partition queries, drive letters, mount-manager operations, volume locking, user prompts and raw operations. `Open-RawDisk` is replaced before authorization tests. Scratch ISO and ADS files are created under a new GUID temporary directory and removed in `finally`; streams are memory-backed and the JSONL log is in that directory. This is a static safety assessment, not a Windows execution result.

- Copy/compare: copy byte count, destination length, verified count, mismatch offset, short source, injected write callback failure.
- Disk eligibility: valid fake disk and six mutations (SATA, boot, read-only, offline, zero size, zero sector). Device class: removable and fixed positives; null class, non-USB and unknown media negatives.
- Identity: unchanged snapshots; ten individual changes (Serial, UniqueId, Guid, Size, Sector, Model, Number, PartitionSummary, PartitionStyle, Identity); post-write hardware-only comparison accepts changed layout. Write and VerifyOnly phrases checked separately.
- Image: length, canonical path, zero/tiny/wrong extension, MZ and ELF, missing signature/file, hidden file, ADS rejection and Zone.Identifier tolerance; fit and alignment failures and changed image detection. Each variant exercises a different input or state boundary.
- Raw containment: single PhysicalDrive open-site text assertion, location in `Open-RawDisk`, four individually missing authorization gates and null authorization, plus no raw open. Cleanup checks disposal and automount restoration and separately restore failure, retained state and recovery warning.
- Mock flow: success with Write then Read and audit/cleanup; dry run; refused phrase; serial changes after confirmation, after locking and after write; unknown class; lock failure and restoration; remount; cleanup failure; JSONL summary; invalid log directory. Interactive selection asserts one fake device and number. Cancellation and failure observables must remain mapped at their actual boundaries; none of these implies physical hardware coverage.

Supplemental unittest IDs, all under `test_plan_preflight`: `GraphTests.test_ancestor_of_only_one_member_cannot_witness_a_conflict`, `test_block_inline_and_quoted_values_parse_the_same`, `test_dependency_cycle_gets_a_diagnostic`, `test_done_or_unknown_dependencies_do_not_connect_live_steps`, `test_segment_overlap`, `test_transitively_ordered_pairs_are_ignored`; `PreflightCliTests.test_all_checks_only_active_folders_with_steps`, `test_bad_input_exits_two`, `test_clean_and_done_fixtures_pass`, `test_lane_fails_with_gate_of_independent_step`, `test_note_is_counted_but_visible_only_on_request`, `test_overlap_fails_with_gate_of_one_member`. Subtests: clean/done fixtures (2), invalid CLI argument sets (3), path overlap pairs (16, each checked both directions), ancestor/descendant (2); malformed front matter and invalid UTF-8 are separate assertions within bad input. No skip annotations.

## Setup and candidate review

Static counts, not timing measurements: 13 explicit `Get-ImageStream` call sites in the harness, including 3 for the good image; 12 `Invoke-Flow` calls each create fresh state and reset counters. Flow calls reach image validation except the bad-log-directory case, which fails earlier. The flows vary authorization, disk identity, lock, cleanup and output state; repeated reads are not automatically equivalent assertions. One raw source `Get-Content -Raw` supports the single-open-site invariant. No explicit AST parse or function-import loop exists in the test. The analyzer recursively scans separately from the test process. Its external timing is recorded below. Internal parse counts were not measured. Normal script loading is a distinct parser boundary. No evidence yet establishes that an AST can be shared without changing independent job behavior.

Ranked investigation, not change decisions: (1) measure flow setup and image validation, including fixture construction and real validation, while retaining fresh mutable state and distinct failure paths; (2) measure analyzer setup/scan and test import separately, including process startup, before considering reuse; (3) map image path and selection assertions by input, boundary and outcome before any consolidation. No duplicate assertion has been proved removable; flow versus unit checks at different layers are not interchangeable merely because the category matches. Scope includes `Test-Write-LinuxUsb.ps1`, workflow and product in step 02; an added implementation path requires plan amendment first.

## Additional observed evidence

- One `cProfile` run of the Linux preflight, saved at `preflight-profile.txt`, showed eight `Path.read_text` calls and eight `parse_step` calls for eight step files, and two `analyze` calls. The profiled run passed. Profiling overhead and a single sample prevent a speed conclusion; this does not measure PowerShell parsing.
- Windows PowerShell 5.1.26100.10248, stock safe mock harness, three WSL-invoked runs on this snapshot: 90 assertions passed each; elapsed 2.41, 1.41, 1.41 seconds. Raw logs `windows-baseline-{1,2,3}.log` in execution scratch. These times include process startup; the first is not a measured clean machine setup.
- Hosted run `49005992544` on the source snapshot: `plan-preflight` and `test` succeeded. Read-only branch ruleset `27270338` requires a pull request; code-owner review is enabled with zero explicit required approvals. No separate named required status rule was returned by the queried API. The plan nevertheless preserves both job names and semantics. The runner timings below describe this exact push.


## Full repeated gate

Three combined local runs passed Linux plan preflight and 12 supplemental Python cases, Windows static analysis with zero findings, and all 90 Windows mock assertions. The stock Windows mock script ran through Windows PowerShell 5.1.26100.10248 with no elevation, real device calls or physical media writes. The same mock command passed three earlier standalone runs. The local gate uses the workflow's analyzer settings and the official [PSScriptAnalyzer 1.25.0 package](https://www.powershellgallery.com/packages/PSScriptAnalyzer/1.25.0) from temporary Windows storage. Windows blocked DLL loading from the WSL share, so the module was copied to a temporary local folder. This setup occurred before timing. The workflow retains its existing package installation step. Local tests do not time a clean-machine module install.

| Repeat | Plan preflight seconds | Supplemental Python seconds | Analyzer seconds | Windows mock seconds | Full wall seconds |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 0.05 | 0.39 | 3.25 | 1.38 | 5.10 |
| 2 | 0.02 | 0.39 | 2.78 | 1.41 | 4.63 |
| 3 | 0.03 | 0.40 | 2.89 | 1.45 | 4.79 |

Wall times include normal process startup and exclude the scratch module setup. Raw logs are `baseline-full-{1,2,3}.log`. The analysis CLI reported its version and no findings on each run. The harness has no skipped-test summary because it runs assertions directly. All 90 counted assertions passed. This is mock and filesystem fixture evidence.

## Hosted baseline

The exact push run passed the `plan-preflight` and `test` jobs on the recorded base. The Ubuntu preflight job took 5 seconds, including about 1 second each for setup and checkout. The Windows job took 112 seconds. Checkout took 5 seconds, the combined analyzer install and scan 98 seconds and the mock test step 4 seconds. Hosted logs show all 90 assertions passed. The Actions API does not split the analyzer package setup and scan. Both jobs' outcomes stay required by this plan and no artifact upload, live device test, release or deployment occurred. [Actions run](https://github.com/dullroar/posh-flasher/actions/runs/49005992544)
