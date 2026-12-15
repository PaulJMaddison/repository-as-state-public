# Reusable templates

Copy and adapt these files into a project. Replace bracketed placeholders with actual authorised facts. Keep stable rules separate from live state. Examples are illustrative, not executed evidence.

- [Startup and role contract](STARTUP.md)
- [Intent, decisions and roadmap](INTENT_AND_ROADMAP.md)
- [Current gate and work package](GATE_AND_PACKAGE.md)
- [Engineering standards and verification manifest](VERIFICATION.md)
- [Failure, evidence and stage acceptance](RECOVERY_AND_ACCEPTANCE.md)

## Worked example: duplicate payment request (illustrative)

Business intent: one payment instruction must produce at most one accepted payment effect; repeated request identifiers with mismatched payload must be rejected. The owner defines these semantics before implementation. Work package W01 adds idempotency checking; W02 validates concurrency and restart; W03 verifies auditability and failure without extra effects. Existing baseline is pinned; expected outcomes are independently specified in fixtures. The candidate is committed, the executor validates exact selected names, and the verifier checks durable effects rather than only a success status.

If a fixture setup fails after two valid tests, record the failure and bank the two passes at their exact source. Repair within authorised scope; determine whether the changes invalidate earlier evidence. Run outstanding and affected checks only, plus required wider regression. If the owner later identifies a missing requirement (for example reversal handling), add a mandatory package and reassess product acceptance rather than treating the green test suite as proof of completeness.

No real payment, test execution or deployment is implied by this example.
