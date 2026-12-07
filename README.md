<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Prathyuush Raj, founder of Ontral AI. Conceptual illustration: four stacked planes on one probe. The reward reports success: its mark sits on the probe. The requirement was not met: its mark has moved off the probe. I build the systems that check.">
</picture>

I founded [Ontral AI](https://ontral.dev). I build tools that check whether a reinforcement-learning or agent-evaluation environment rewards what its task actually requires, and that record each finding as evidence whose integrity anyone can check.

[**Boundary MCP**](https://github.com/Ontral-AI/ontral-boundary-mcp) &nbsp;·&nbsp; [**Preprint**](https://doi.org/10.5281/zenodo.24668756) &nbsp;·&nbsp; [Ontral AI on GitHub](https://github.com/Ontral-AI) &nbsp;·&nbsp; [ontral.dev](https://ontral.dev)

## Ontral Boundary MCP

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/boundary-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/boundary-light.svg">
  <img src="./assets/boundary-light.svg" width="100%" alt="Simplified architecture as a stack of planes on one probe: surfaces (MCP, CLI, Python), one engine, Docker with the network denied by default, reward on the probe, oracles with the mark off the probe, and replay on fresh state.">
</picture>

`released` &nbsp;`v1.0.0` &nbsp;`Apache-2.0`

**Audit a reinforcement-learning or agent-evaluation environment before anyone trains on it.**

Boundary measures the grader's reward separately from requirement oracles that never read the grader's verdict. It tests the isolation the environment declares, and it promotes a suspected defect to *confirmed* only after replaying it on fresh environments with controls, against an approved specification.

Results are written as evidence packets whose integrity a third party can verify. When the environment changes, Boundary reports which earlier evidence can be reused, must be rerun, is invalid or is unknown. It never calls an environment safe: unknown and unsupported outcomes stay visible instead of being counted as passes.

```sh
uvx ontral-boundary-mcp --help
```

| Release qualification | Recorded |
| :-- | :-- |
| Docker acceptance cases | 68 / 68 |
| Required CI checks | 14 / 14 |
| Tools · resource templates · prompts | 12 · 12 · 4 |

<sub>Self-reported release qualification, not external validation or a measure of detection accuracy. Provenance, including one failed post-publish job, is in the details below.</sub>

[Source](https://github.com/Ontral-AI/ontral-boundary-mcp) · [Release v1.0.0](https://github.com/Ontral-AI/ontral-boundary-mcp/releases/tag/v1.0.0) · [PyPI](https://pypi.org/project/ontral-boundary-mcp/)

<details>
<summary><b>Boundary engineering details and provenance</b></summary>
<br>

**Where the release numbers come from.** Docker cases and required checks come from the project's own public CI run on the release commit; the 14 / 14 count is stated in the release notes. The tool-surface counts come from the release's frozen tool surface. The release workflow's post-publish install-check job failed because the project's resolver cooldown hid the just-published version; a separate clean install from PyPI passed, and the workflow was corrected after release.

**Agent infrastructure.** One engine behind an MCP server, a CLI and a Python API. Spec approval is deliberately left out of the API.

**RL and evaluation environments.** Reward-integrity, solvability, grader-consistency and determinism checks on Harbor tasks.

**Requirement-based evaluation.** Five oracle kinds, from state invariants to held-out assertions. With no oracle, the result is `NO_INDEPENDENT_ORACLE`, never the grader's verdict.

**Runtime isolation.** Docker with network denied by default; cross-run, persistence, hidden-state and reset checks using harmless markers.

**Reproducible experiments.** Confirmation replays a deterministic recipe on fresh environments built from a verified snapshot. Witness replay re-derives results instead of importing them.

**Evidence and provenance.** Canonical JSON, SHA-256 content digests, content-addressed artifacts, optional Ed25519 signatures trusted only through the verifier's own keys.

**Change-scoped revalidation.** Typed dependencies decide reuse, rerun, invalid or unknown. Unknown is never reused.

</details>

## Research

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/research-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/research-light.svg">
  <img src="./assets/research-light.svg" width="100%" alt="Preprint cover, not peer reviewed: Evidence-driven integrity auditing for agent evaluation environments. Reservation Lab fixture, hosted CI record: reward 1; retry requirement R2 violated, marked off the probe; confirmed 3 of 3.">
</picture>

**[Read the preprint](https://doi.org/10.5281/zenodo.24668756)** · Prathyuush Raj, Ontral AI · Zenodo, 30 November 2026 · not peer reviewed

It is a controlled study of Boundary 1.0.0, designed and carried out by me as its developer. The project's Reservation Lab fixture contains a deliberately planted defect. On it, a probe written by the project that ignores idempotency keys earned full reward while violating the retry requirement. The defect was confirmed in 3 of 3 fresh-state reproductions, and the repaired grader rejected it.

The paper asks what has to be true before a suspected discrepancy is recorded as a defect, what a third party can check about that record, and what survives when the environment changes.

### What the paper reports against itself

- The verifier caught every alteration that left a digest inconsistent, but it accepted re-sealed forgeries, either unsigned (when no signature was required) or re-signed with a key it trusts. A seal shows that a record is consistent, not that it is right.
- On the project's labeled suite, on a Docker Desktop workstation, 1.0.0 confirmed 6 of 8 defects with 3 false positives (its pre-release baseline confirmed 7) and failed its own regression gate.
- On eight Terminal-Bench 2.0 tasks it returned no verdict on solvability or reward soundness, including the four where others report defects.
- Two of five confirmation attempts ended unresolved because the specification had not been approved in the workspace where they ran, even though the shortcut reproduced every time.
- Every specification approval, the step meant to come from a person, was simulated by test code. Nothing has been independently replicated.

## How I think about it

**A report is not the outcome.** An exit status is a system's account of itself. The outcome has to be observed separately.

**A reward is not the requirement.** A reward records what a grader happened to check, not what the task required.

**A declaration is not the behaviour.** Isolation, determinism and clean resets are claims an environment makes about itself until something tests them.

**Integrity is not correctness.** A matching digest shows that a record is internally consistent, and a valid signature shows which key holder sealed it. Neither shows that the record is right.

Each of these has a cost I accept. Specifications are designed to be approved by a person, at a terminal or in the MCP host's form; tool arguments, repository files and the Python API cannot approve, so without an approval Boundary confirms nothing. Only replay on fresh environments with controls can make a finding *confirmed*. And because `UNKNOWN` is a result, the honest answer on an unfamiliar environment is often no verdict.

## Next: Ontral MCP

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ontral-mcp-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/ontral-mcp-light.svg">
  <img src="./assets/ontral-mcp-light.svg" width="100%" alt="Ontral MCP, in development, details at release. Abstract mark: an unfinished, mostly dashed plane with a probe arriving at an empty ring.">
</picture>

An upcoming open-source project for investigating agent executions. Details will be published at release.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/close-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/close-light.svg">
  <img src="./assets/close-light.svg" width="100%" alt="Reward is not proof. Evidence has to survive examination. Beside the line, the small stack of planes: on the middle plane the mark still sits off the probe.">
</picture>

**Ontral AI** · [ontral.dev](https://ontral.dev) · [github.com/Ontral-AI](https://github.com/Ontral-AI)<br>
**Contact** · [prathyuushraj@gmail.com](mailto:prathyuushraj@gmail.com) · [LinkedIn](https://www.linkedin.com/in/prathyush-raj/) · [X (@PrathyuushR)](https://x.com/PrathyuushR)
