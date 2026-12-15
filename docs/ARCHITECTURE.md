# Architecture and workflow

All diagrams are conceptual, editable Mermaid, not measured comparisons.

## Conversation-dependent continuity

```mermaid
flowchart LR
  H[Prior chat history] --> C[Current chat context]
  C --> A[Reasoner]
  A --> W[Code and tests]
  A --> H
  W --> R[Repository]
  H -. "Lost rationale on reset if not persisted" .-> N[New reasoner]
  R --> N
```

Persistent context can be valuable; the risk is relying on it as the sole record of intent, accepted state or rationale.

## Repository-as-State

```mermaid
flowchart TD
  O[Human product owner] --> I[Intent and protected acceptance]
  I --> R[Authoritative repository state]
  R --> X[Task-specific reconstruction]
  X --> Q[Replaceable reasoner]
  Q --> P[Bounded candidate and manifest]
  P --> E[Scoped execution harness]
  E --> V[Independent validation]
  V -->|Accepted transition| R
  V -->|Blocked or failed| F[Durable failure record]
  F --> R
  V -->|Product acceptance boundary| O
```

Repository state distinguishes the accepted baseline from candidate changes, unresolved failures and active authority. Evidence is not accepted solely because it is committed.

## Reconstruct after a reset

```mermaid
flowchart LR
  S[Fresh session] --> A[Read startup and intent]
  A --> G[Read live gate and rules]
  G --> B[Verify revision and evidence]
  B --> D[Retrieve relevant source and decisions]
  D --> U{Enough state and authority?}
  U -->|Yes| W[Continue bounded work]
  U -->|No| M[Retrieve missing records or escalate]
  M --> G
```

## Reasoning and execution separation

```mermaid
sequenceDiagram
  participant R as Reasoner
  participant G as Git state
  participant E as Executor
  participant V as Verifier
  R->>G: Commit candidate and exact manifest
  E->>G: Read manifest and pin source
  E->>E: Preflight and execute approved scope
  E->>G: Persist raw receipts and diagnostics
  V->>G: Compare observed and expected outcomes
  V->>G: Record acceptance or outstanding work
  R->>G: Reconstruct next task
```

## Implementation and product correctness

```mermaid
flowchart TD
  D[Human-owned business destination] --> P[Provisional roadmap]
  P --> C[Candidate implementation]
  C --> T{Specified behaviours pass?}
  T -->|No| F[Repair within scope]
  F --> C
  T -->|Yes| B{Product acceptance criteria met?}
  D --> B
  B -->|No| G[Identify missing requirement]
  G --> P
  B -->|Yes| A[Owner accepts scope]
```

This loop prevents passing implementation tests from becoming a substitute for business acceptance. Owner changes to the destination itself require explicit recorded authority.

## State contracts

- **Intent:** outcome, audience, non-goals, safety, independent acceptance.
- **Gate:** current candidate and baseline, active scope, identity, evidence, outstanding work, next permissible action.
- **Work package:** material behaviour, dependencies, independent expectations, exclusions, budgets.
- **Receipts:** immutable or content-addressed observations with environment and source bindings; restricted evidence may live outside Git with safe references.
- **Decision:** approved rationale, alternatives, implications, supersession and owner.
- **History:** superseded gates and failures remain discoverable without making them active authority.

See [templates](../templates/README.md). Git provides revision identity and diffability, not automatic atomicity across external systems, security or proof of correct execution.
