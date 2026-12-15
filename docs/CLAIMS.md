# Public claims register — practical guidance and frozen research

This register supplements, never supersedes, the canonical research release. The paper's final claims boundary controls its empirical interpretations. The practical guide is dated 15 December 2026 and not part of the original experiment.

| ID | Claim | Classification | Supporting evidence and limitations |
|---|---|---|---|
| R01 | P0 was executed once and classified mixed methodology and model failure. | Research result | [Results](../paper/sections/11-results.tex); no causal correctness interpretation. |
| R02 | P1: both 18/30 behaviours, 30 agreements, 2/3 task passes each. | Bounded research observation | [Results](../paper/sections/11-results.tex); small matched sample, stochastic model, no equivalence/non-inferiority. |
| R03 | P2: both 0/39 behaviours, 39 agreements, 0/12 candidate passes each. | Bounded research observation | [Results](../paper/sections/11-results.tex); floor effect, no positive evidence of preservation. |
| R04 | Subject C: A 12/30, B 15/30; 25 agreements, five disagreements (1 A, 4 B); full passes tied 2/9. | Bounded research observation | [Results](../paper/sections/11-results.tex); three repetitions per task, nine matched units, nested behaviours, heterogeneity, descriptive direction only. One cross-repository step, not full external validity. |
| R05 | The research investigates predecessor reasoning-session history after accepted transitions. | Research design | [Method](../paper/sections/10-experimental-method.tex); matched task/model/tools/environment; do not generalise to arbitrary interrupted work. |
| A01 | Persist authoritative state; reconstruct computation; separate state and active context. | Architectural principle | [Architecture](../paper/sections/03-repository-as-state.tex), [documentation](../paper/sections/18-durable-documentation.tex); not a proven universal law. |
| A02 | A live gate, work packages, independent checks, human-owned destination and evolving roadmap are useful practices to adopt. | Engineering recommendation | [Operating model](OPERATING_MODEL.md), [methodology](METHODOLOGY.md); not tested as a causal intervention. |
| O01 | The author reports long-running development, fresh sessions and separate execution using repository authority. | Author observation | [Case study](CASE_STUDY.md); private operating records and self-report, no public reset denominator, independent replication or control. |
| O02 | Selected batches retained prior verified results and recovered outstanding checks. | Observational case evidence | [Case study](CASE_STUDY.md), dated private-record aggregates; scope-specific, not a counterfactual saving. |
| O03 | A formal storage-stage acceptance recorded 1,284 named passing executions. | Observational case evidence | [Case study](CASE_STUDY.md); not unique tests, not production certification or measured coverage. |
| O04 | Owner identified missing question discovery in a proactive product roadmap. | Author-supplied case account | [Case study](CASE_STUDY.md); proposed stage corrections, not implemented outcomes; no general factory verdict. |
| O05 | Approximately £20/month subscription supported extensive interactive development in the author's experience. | Author observation | [Economics](ECONOMICS.md); no invoice/usage export or measured utilisation period; separate infrastructure/human costs, no guarantee. |
| H01 | Fresh reconstruction or tiering can reduce resources under certain workloads. | Hypothesis | [Cost model](../paper/sections/07-cost-model.tex), [tiering](../paper/sections/05-tiered-execution.tex); rediscovery may defeat savings. |
| H02 | Scoped roles and shorter-lived credentials may improve security. | Hypothesis | [Security](../paper/sections/09-security.tex); requires adversarial evaluation and external controls. |
| H03 | Cross-model continuity, superior productivity, lower total cost and reduced risk of wrong-product delivery. | Open hypotheses | [Future research](FUTURE_RESEARCH.md); no controlled evidence establishes these claims. |

## Non-negotiable limits

Do not pool P1, P2 and Subject C. No post-hoc equivalence, superiority or non-inferiority inference. Do not treat behaviour observations as independent replicates. Do not turn engineering receipts into research outcomes or a pass count into product correctness. No claims of general token, latency, monetary or provider-serving superiority, security improvement, universal sufficiency, cross-model generality or external replication.

The manuscript discusses public auditability and protected evidence in [reproducibility](../paper/sections/22-reproducibility.tex). This deliberately limited public repository does not contain all the supporting private materials or permit byte-for-byte recreation. Public disclosure of new identifiable evidence requires separate review. Later operational observations must be clearly dated and separately classified.
