# Practical adoption guide

## Start small

Choose a bounded existing subsystem with known business semantics and real tests, not an entire organisation's programme on day one. Assign an accountable product owner and a reviewer; define who may edit, execute, approve deployment, change requirements and handle secrets. Establish version control, reliable build/test commands, safe fixtures and a way to retrieve operational facts. Keep today's existing accepted baseline.

A suggested structure (adapt to your conventions):

```text
AGENTS.md
README.md
engineering/
  INTENT.md
  ARCHITECTURE.md
  RULES.md
  CURRENT_GATE.md
  WORK_PACKAGES.md
  decisions/
  manifests/
  evidence/
src/
tests/
```

Do not duplicate a mature team's issue tracker or ADRs just to follow this layout. Link to the authoritative version of external records, and define how to resolve stale links and inaccessible data. Use a compact startup file to route retrieval, not a massive prompt or transcript.

## First implementation cycle

1. Write the actual business destination and non-goals, including independent acceptance examples. Record existing architecture and hard constraints.
2. Define current accepted baseline with Git identity, test scope, limitations and outstanding work. If prior evidence is missing, explicitly say unverified.
3. Define a few independently reviewable work packages. Choose a first batch with material behaviours, affected callers, assertions, dependencies and execution bounds.
4. Give the reasoner read/write access only to approved source and docs; verify actual repo state. Review its proposed changes and tests. Commit candidates, not unverified claims.
5. Provide the separate execution worker exact source, manifests, expected selections and environmental constraints. Capture receipt identities, stdout/stderr and exit codes, verification results and cleanup.
6. Accept at the stated scope, then start a fresh conversation and reconstruct from repository state. Compare the reconstructed intent, current gate, prior evidence, unknowns and next action with the known baseline. If the new agent misses a fact, improve its authoritative representation rather than merely repeating the chat.
7. Track reconstruction and engineering time, tool usage, failures, rework and cost. Expand only when the process works for your setting.

## Example: ChatGPT, GitHub and Codex

One possible workflow uses ChatGPT as an architecture/implementation reasoner with authorised GitHub access, GitHub as the durable state store, and Codex as an execution worker with access to an approved local or cloud test environment. Different configurations have different permissions and usage limits. The same contracts can be used with other reasoning models, editors, CI or human operators.

**Fresh reasoning session prompt:**

> Read AGENTS.md and the live gate at the authorised repository and branch. Verify the current revision and accepted baseline, read intent and governing rules, inspect affected source and tests. Reconcile pending work and continue substantive changes within authorised scope until an actual consolidated verification or owner boundary. Commit candidate code/tests and exact handoff; do not invent execution results or change protected scope. Record any blocker durably.

**Execution prompt:**

> Read the exact committed manifest named in the current gate. Verify source identity and authority, preflight the environment, run only the declared commands and selectors within budgets, capture raw receipts and independently compare names/results. Preserve accepted evidence and protected resources. Stop on unexpected result or scope mismatch; report actual counts, identities, failures, cleanup and outstanding work. Do not change product behaviour, tests or acceptance criteria.

If your environment uses a CI pipeline, it can fill the execution role. If it uses a manual test host, the same manifest and evidence contract apply. Never give production permissions to an agent merely because a build/test needs cloud access.

## Adoption acceptance checklist

- New human or agent can locate the product outcome, hard boundaries and active task without prior chat.
- Accepted, pending, failed, and superseded states are unambiguous.
- Verification is bound to source, environment and independent expected results.
- At least one fresh-session reconstruction and one recovery exercise have actually been performed; their omissions and costs are recorded.
- A business acceptance check can reveal an implementation that passes all current tests but misses the intended product.
- Secrets and protected evidence are inaccessible outside their intended boundary.
- The owner can redirect roadmap and see that subsequent agents follow the durable correction.

For a worked example, use the [templates](../templates/README.md). The [operating model](OPERATING_MODEL.md) defines the full lifecycle. Adoption outcomes should be assessed in your own environment; the research does not certify any particular implementation.
