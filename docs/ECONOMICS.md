# Economics and resource efficiency

## What was observed

As reported by the author in the 15 December 2026 methodology brief, a standard ChatGPT Plus subscription costing approximately **£20 per month** in his experience has supported extensive AI-assisted engineering activity across much of the day without routinely exhausting subscription usage limits. The workflow separates interactive reasoning and GitHub changes from mechanical compilation and verification on approved Azure infrastructure.

This is an author-reported subscription experience, not an independently verified invoice, token count, continuous 24-hour execution record or general pricing statement. The observation is current to the brief; a precisely measured utilisation period and complete provider usage export are unavailable. Actual limits, models, plan terms and prices can vary. No unlimited usage, guaranteed availability or unattended execution is promised.

## Why it may be efficient

- **Fresh reasoning at durable boundaries:** retrieve current intent, gate and relevant source instead of repeatedly supplying the entire conversation. Reconstruction still costs time and tokens.
- **Selective context:** retrieve the relevant files and dependencies; do not blindly load the repository.
- **Role separation:** spend high-capability reasoning on architecture, implementation and difficult diagnosis; let a constrained executor run mechanical work. Handoffs and failures consume resources too.
- **Consolidated batches:** avoid unnecessary approval and staging cycles where work shares dependencies.
- **Evidence reuse:** preserve valid test results and compatible compiled artefacts; rerun affected checks when necessary, not blindly.
- **Appropriate infrastructure:** use a suitable build host where it improves development turnaround. Cloud speed is not free; idle compute, storage and network costs count.

These are design mechanisms and observed practices, not experimentally established savings. The paper's naive quadratic full-history replay curve is a theoretical stress case. Managed persistent agents using compaction, caching and retrieval can also have bounded input per task. Fresh reconstruction may be more expensive than retaining relevant history.

## Account for the whole system

| Cost component | Measurement |
|---|---|
| Interactive AI subscription | Actual invoiced fee, period, included entitlements; distinguish other plans and API usage |
| Metered model/tool calls | Actual provider-visible usage and charges, if exposed; do not translate subscription activity into hypothetical API spend |
| Compute | Provisioned and active build/test time, idle time, VM/container and managed-service billing |
| Storage and network | Disks, retained databases, logs, egress and backups |
| Human effort | Architecture, implementation oversight, review, verification, rework and incident time |
| Failed work and handoffs | Retries, rediscovery, rejected changes, context retrieval, cleanup and recovery |

Track cash expenditure and economic resource consumption separately (credits offset bills but do not eliminate consumption). A useful total cost model is subscription + metered services + infrastructure + tools + valued human effort; report the period and assumptions, and avoid double counting included entitlements. Do not sum unavailable values as zero.

## Instrument a fair comparison

Record per accepted package: task class, source identities, session condition, reconstruction files/bytes/searches, observed tokens if available, tool calls, wall and active human time, build/test time, failed attempts, verified behaviour, defects/rework, and actual billed charges. Keep infrastructure and task quality matched for comparative studies; count failed attempts and rediscovery, not just successful output. Track usage-limit interruption separately from token usage; a usage percentage is not necessarily a token percentage.

Measure complete dependent sequences as well as individual tasks. Compare persistent managed sessions, fresh reconstruction and hybrid handoffs using equal acceptance criteria. Report missing data and variance. No provider-internal GPU or cache cost can be inferred from client counters alone.

See the [paper](../Repository-as-State-v1.0.0.pdf), sections on economics and tiered execution, [case study](CASE_STUDY.md) and [future research](FUTURE_RESEARCH.md).
