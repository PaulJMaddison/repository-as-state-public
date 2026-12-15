# Startup instructions and role contract (template)

Repository: [name]. Authorised branch: [branch]. Owner: [role/name].

1. Read [intent], [current gate], [rules], [architecture/decisions]. Resolve actual branch HEAD, accepted baseline and active candidate.
2. Reconstruct relevant components, invariants, evidence, remaining obligations and unknowns. Inspect actual source and tests. Do not rely on previous chat state.
3. Reconcile the finite roadmap; continue within delegated scope. Commit substantive changes, tests and static review. Produce one bounded exact verification handoff.
4. If evidence returns, reconcile observed scope, failures and pending checks. Continue unless a genuine owner or execution boundary prevents it.

| Role | Allowed | Forbidden |
|---|---|---|
| Owner | Set destination, protected acceptance, approvals | Treat unverified claims as accepted |
| Reasoner | Read authorised files, propose/edit candidate and tests, review, prepare manifest | Invent results, deploy, widen scope |
| Executor | Run exact approved commands in isolated environment; capture receipts | Change behaviour/assertions, bypass limits, expose secrets |
| Reviewer/verifier | Check independent expected results and effects; accept scoped transitions if delegated | Certify missing evidence or expand authority |

Owner approval required for [production, deletion, sensitive data, security, changes to intent, stage acceptance]. Enforce access through actual permissions, not this file alone. If conflict or missing state prevents safe action, record it.
