# Repository-as-State

**Paul Maddison — research release v1.0.0 and practical engineering methodology**

**AI reasoning can be disposable. Engineering knowledge must be persistent. Product direction must remain human-owned.**

Repository-as-State (RaS) is a way of organising complex AI-assisted software development around authoritative, versioned engineering state rather than the survival of a particular AI conversation. A fresh reasoner reads the product intent, architecture, live gate, relevant implementation and verification evidence; it continues bounded work under human-owned constraints. An execution harness runs the authorised checks and records what happened. The repository preserves what the next engineer needs to know.

This public repository contains the frozen research paper and a separately developed practical guide. The private research workspace, protected experimental material, proprietary product implementation and operational receipts remain private. The guide is not a revision of the paper or a new controlled study.

## Start here

| Reader | Start with |
|---|---|
| CTO, product or engineering leader | [Methodology and product direction](docs/METHODOLOGY.md) |
| Architect | [Architecture and workflow diagrams](docs/ARCHITECTURE.md) |
| Engineering team | [Operating model](docs/OPERATING_MODEL.md) and [adoption guide](docs/ADOPTION.md) |
| Engineer ready to try it | [Reusable templates](templates/README.md) |
| Cost-conscious adopter | [Economics and resource efficiency](docs/ECONOMICS.md) |
| Researcher | [Claims and limitations](docs/CLAIMS.md), [case study](docs/CASE_STUDY.md) and [future research](docs/FUTURE_RESEARCH.md) |

See the [FAQ](docs/FAQ.md) for trade-offs and common misunderstandings.

## Research paper (unchanged)

[Repository-as-State v1.0.0 — canonical PDF](Repository-as-State-v1.0.0.pdf) investigates whether predecessor reasoning-session continuity is necessary after accepted software-engineering transitions when authoritative project state is preserved externally. The canonical release paper is 35 pages; SHA-256:

`aee0b54fe7b14d487e0102fc44b145e5f9430d8bf6169d87cb825dd64edfc7f5`

The accepted empirical evidence is:

- P0: executed once; mixed methodology and model failure; no causal correctness interpretation.
- P1: 18/30 behaviours in both persistent and fresh conditions, 30 agreements, both 2/3 tasks passed.
- P2: 0/39 in both conditions, a floor effect, **no positive evidence of successful behavioural preservation**.
- Subject C: persistent 12/30, fresh 15/30, 25 agreements, five disagreements, full passes tied 2/9. Nine matched task-by-repetition units, three repetitions per task; behaviours are nested, not 30 independent trials.

The studies are not pooled. These bounded results do not establish superiority, inferiority, equivalence/non-inferiority, universal repository sufficiency, resource or cost benefits, security benefits, cross-model generalisation or population-level generalisation. See [manuscript source](paper/main.tex) and [claims register](docs/CLAIMS.md).

## The practical operating principle

The repository remembers; the AI reasons; the execution harness executes; the human owns the product direction. The destination is fixed by the owner; the roadmap evolves as engineering reveals gaps. This is a recommended operating model informed by experience, not a scientifically proven universal law.

The author reports using this model for extensive development with a roughly £20/month ChatGPT Plus subscription. This is a subscription-only observation, not a total project cost, unlimited usage promise or comparative benchmark. See [economics](docs/ECONOMICS.md).

## This repository uses RaS

[Startup instructions](AGENTS.md) · [Product intent](project/INTENT.md) · [Current gate](project/CURRENT_GATE.md) · [Work packages](project/WORK_PACKAGES.md) · [Decision record](project/DECISIONS.md)

## Citation and licence

See [CITATION.cff](CITATION.cff) for the paper citation and [LICENSE](LICENSE) (Apache 2.0). Cite the practical documentation separately by its Git commit and date; it is not part of the frozen v1.0 experimental results.
