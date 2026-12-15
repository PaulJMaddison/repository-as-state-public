# FAQ

**Is this just Git or AGENTS.md?** No. Git, context files, tests and durable execution are established practices. RaS focuses on authority, accepted transition boundaries and the marginal value of predecessor session history. The practical guide combines existing engineering practices into an operating model; it does not claim novelty for each component.

**Do I have to abandon persistent agents?** No. Persist state independently, retain conversation context when it helps, and reset when appropriate. A mid-task reset is different from a post-acceptance reset and may be expensive.

**Does it make AI stateless?** The model can reason from supplied context; products may retain memory, caches, histories and tool state. RaS makes continuity independent of a particular reasoning session where sufficient authoritative state exists.

**Can a different model resume the work?** The role contracts allow it, but equivalence or cross-model generality is unproven. Verify reconstruction and outcomes.

**Can I run it all day for £20?** The author reports extensive activity on that subscription; no guaranteed limits, total-cost claim or unattended execution promise. See [economics](ECONOMICS.md).

**Why not a fully autonomous software factory?** Automation can implement the wrong specification. Product discovery and acceptance need explicit ownership. The [case study](CASE_STUDY.md) illustrates one failure mode, not a universal prohibition.

**Are thousands of passing tests enough?** No. They establish observed scoped behaviour; missing requirements, untested risks and commercial fit remain separate.

**Should I rerun every test after each change?** Run affected checks and required broader regressions; bank compatible evidence with exact scope and reopen it when impact or new evidence warrants.

**Does RaS require Azure, Codex or ChatGPT?** No. Use any appropriate reasoner, Git host, execution harness and verifier. The examples are implementation choices.

**Is the research proven?** It contains bounded mixed observations, not general proof. See [claims](CLAIMS.md).

**How do I start?** Try the [adoption guide](ADOPTION.md) and [templates](../templates/README.md) on one subsystem.
