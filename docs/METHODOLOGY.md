# The Repository-as-State methodology

## Origin and purpose

RaS emerged from the author's work developing a complex business intelligence system, KynticAI, with a human architect, AI reasoning and separate execution. Early practical observations motivated the narrower research question in the [paper](../Repository-as-State-v1.0.0.pdf): what marginal value does predecessor reasoning-session history provide after an accepted transition? The present guide describes a subsequent engineering practice, not a new result of that research.

Language-model inference operates on the context supplied to it. A chat product can retain history, summaries, memory and tool state; none is the same as an independently inspectable authoritative project record. Context windows are finite. Long discussions contain rejected approaches, obsolete requirements, experiments and repeated information. Compaction and selective retrieval can help, but critical rationale may be omitted or stale. Conversely a fresh session can incur substantial rediscovery. Do not equate starting a new chat with free computation or assume long chats always degrade.

**The repository remembers; the AI reasons; the execution harness executes; the human owns the product direction.**

Persist the consequences of decisions, not every thought: requirements, invariants, rationale, rejected alternatives when material, schemas, tests, dependencies, source identities, evidence, and outstanding obligations. Keep the current gate short and link to history. A repository can be far larger than the active reasoning context. Retrieve task-relevant files, then expand the view when dependencies require it.

## Four responsibilities

| Responsibility | Authority |
|---|---|
| Product owner | Commercial purpose, protected acceptance, risk appetite, scope and release decisions |
| Engineering reasoner | Source inspection, architecture, implementation, tests, static review, proposed work packages |
| Execution harness | Bounded build, test and environmental actions against explicit manifests; raw receipts |
| Verifier / reviewer | Check receipts, independently specified outcomes and source identity; recommend acceptance or rejection |

These are roles, not necessarily distinct vendors or models. A human may fill any role. Independent acceptance is a property of the oracle and evidence path, not of calling two instances of an AI. See [architecture](ARCHITECTURE.md) and [operating model](OPERATING_MODEL.md).

## Accepted transitions and fresh reasoning

A Git commit alone is not acceptance. Separate accepted baseline, candidate code, executable identity, evidence commit, and active authority. Record intermediate failures and partial success without presenting them as accepted. Reset after an accepted boundary, or after a deliberately recorded blocked handoff with explicit pending work. The latter is practical interruption recovery, not the paper's controlled post-acceptance condition.

On resume, reconstruct current intent and constraints from the authoritative revision; verify the gate against actual files, status and receipts. Never continue from a stale conversation summary if the repository disagrees. If essential state lives outside Git (deployment state, private records, database facts), identify its authoritative source and authorised access; persist safe references, not secrets or fabricated snapshots. Model or harness switching uses the same contract, but cross-model success is not guaranteed.

## Fixed destination, dynamically evolving roadmap

The destination is the owner's intended business outcome, required semantics, safety boundaries and product acceptance criteria. It remains authoritative until explicitly changed by the owner. The roadmap is a finite, provisional set of engineering obligations.

At each batch boundary:

1. Compare delivered behaviour and planned work with the business destination, not merely the previous implementation.
2. Identify gaps from source, customer scenarios, failures, research or measured bottlenecks. Record evidence and uncertainty.
3. Classify a gap as mandatory, optional, hypothesis or a proposed destination change.
4. Add, reorder, split, combine or retire work packages with reasons and independent acceptance criteria. Preserve accepted evidence at its original scope and reassess affected claims.
5. Seek owner approval only for changes to the destination, protected acceptance or risk boundaries. Routine engineering choices within delegated scope do not need repeated approval.

A roadmap correction becomes durable project knowledge by changing the authoritative intent/decision record, obligation checklist and gate in Git. Do not just mention it in chat. Preserve superseded decisions with an explicit replacement; do not quietly rewrite history.

## Why implementation automation can deliver the wrong product

A software factory can efficiently turn a specification into code, test it, repair failures and declare completion. If its work-package backlog omits a capability fundamental to the business, it may be optimising the wrong objective. More passing tests will not test the missing requirement. Implementation correctness asks whether the system meets specified behaviour; product correctness asks whether those behaviours satisfy the actual commercial purpose.

In the anonymised intelligence-system case in [case study](CASE_STUDY.md), deterministic answers to supplied questions were being developed successfully. The owner's destination was a proactive intelligence flywheel, including discovery of the questions worth asking. The roadmap had not explicitly allocated that discovery capability. Human intervention corrected the work packages rather than discarding valid engineering work.

That is a concrete failure mode for automated development, not proof that all autonomous approaches are infeasible. A factory that includes strong product discovery, independent acceptance and human correction may avoid it. The critical distinction is delegated implementation autonomy versus responsibility for discovering and validating the right product.

## Practical guardrails

Prefer substantive related batches rather than approval after every tiny commit. Use independent expected outcomes, not the implementation as its oracle. Match assurance to risk; routine unit tests need not become scientific experiments. Reopen prior evidence when changed dependencies, environments or new contrary evidence invalidate its scope. Freeze protected verification manifests once dispatched; negotiate scope changes explicitly. Stop for genuine ambiguity in product intent, missing authority, unexpected executable results or irreversible action. Document unknowns and preserve failures.

A team can use persistent sessions where they help and still adopt RaS. It is an authority and recovery discipline, not a requirement to reset on every task or to use a specific AI provider.
