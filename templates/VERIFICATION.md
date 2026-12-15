# Engineering rules and verification handoff (template)

Rules: review source and affected callers before edits. Test normal, boundary, malformed, missing, duplicate, concurrent, interrupted/restarted and failure cases where applicable; include observable errors and safe cleanup. Independently specify expected outcomes. No assertion weakening. Apply broader regression at subsystem and stage boundaries.

## Manifest

- Manifest ID, immutable candidate source/tree, baseline and approved branch: [ ].
- Toolchain/environment/fixtures, identity checks and prerequisites: [ ].
- Permitted actions and exact exclusions: [ ].
- Time, cost and resource budgets, progress/stop rules: [ ].
- Build commands, targets, feature flags and expected artefacts: [ ].
- Full/ignored inventory and selected-list expectations: [ ].
- Exact tests/commands, expected exit codes, names and counts: [ ].
- Independent effects/oracle: [ ].
- Receipts location and required raw fields: [ ].
- Preservation and cleanup rules; approval needed for destructive actions: [ ].
- Allowed mechanical recovery and forbidden behavioural repair: [ ].

Example neutral command record (replace with actual commands; do not run blindly):

```yaml
manifest_id: W01-W03
source_sha: REPLACE_WITH_APPROVED_SHA
build:
  command: REPLACE_WITH_EXACT_COMMAND
  timeout_seconds: 300
checks:
  - id: T01
    command: REPLACE_WITH_EXACT_TEST_COMMAND
    expected_names: [duplicate_request_has_one_effect]
    expected_exit_code: 0
    timeout_seconds: 60
stop_on_unexpected_result: true
production_access: false
```

Executor must report actual exit, names, counts, source/environment, timings, diagnostics, effects and cleanup. No test pass can be inferred from compile success. Validate selected scope before dispatch.
