# Prathyuush Raj

**Founder, Ontral AI · AI Systems Engineering & Research**

AI infrastructure · Agent evaluation · Execution integrity · Reinforcement learning

I build infrastructure for examining whether AI systems actually accomplish what they report.

My work focuses on agent execution integrity, reinforcement learning environments, reward–requirement discrepancies, and reproducible evidence — the systems-level problems that arise when observed success is mistaken for correctness.

Building **[Ontral AI](https://ontral.dev)** — the integrity layer for AI systems.

[Website](https://ontral.dev) · [GitHub Organization](https://github.com/Ontral-AI) · [Research](https://doi.org/10.5281/zenodo.24668756)

---

## Selected Engineering Work

### [Ontral Boundary MCP](https://github.com/Ontral-AI/ontral-boundary-mcp)

`Released · v1.0.0 · Apache-2.0`

Open-source infrastructure for evidence-driven integrity auditing of reinforcement learning and agent-evaluation environments.

Boundary examines whether an environment's reward accurately reflects its specified requirements, whether declared isolation assumptions hold, and whether suspected defects survive fresh-state reproduction.

**Core engineering capabilities**

- Separate reward observations from independently specified requirement oracles.
- Investigate reward hacking, hidden-state exposure, persistence, and cross-run contamination.
- Confirm suspected defects through controlled fresh-state reproduction against approved requirements.
- Produce verifiable evidence packets with SHA-256 digests, optional Ed25519 signatures, and replayable witnesses.
- Scope evidence revalidation when an environment changes.
- Expose one auditing engine through an MCP server, CLI, and Python API.

| Release qualification | Recorded result |
| :--- | :--- |
| Required Docker acceptance cases | 68 / 68 |
| Required CI checks | 14 / 14 |
| MCP tools | 12 |
| MCP resource templates | 12 |
| MCP prompts | 4 |
| Distribution | GitHub · PyPI · MCP Registry |

These are project release-qualification results, not external validation or generalized defect-detection accuracy.

[Source code](https://github.com/Ontral-AI/ontral-boundary-mcp) · [Release](https://github.com/Ontral-AI/ontral-boundary-mcp/releases/tag/v1.0.0) · [PyPI](https://pypi.org/project/ontral-boundary-mcp/)

### Ontral MCP

`In development · Upcoming open-source project`

Infrastructure for investigating agent executions — applying the same evidence-driven engineering discipline to examining what an agent actually did.

Details will be published at release.

---

## Research

### Ontral Boundary: Evidence-Driven Integrity Auditing for Agent Evaluation Environments

**Prathyuush Raj · Independent Researcher · Ontral AI**

Research preprint · November 2026 · Not peer reviewed

A controlled systems study examining reward–requirement discrepancies, fresh-state defect confirmation, evidence verification, and change-scoped revalidation in agent-evaluation environments.

The work investigates a fundamental distinction: an implemented reward describes what a grader observed, not necessarily whether the underlying task requirements were satisfied.

The study reports both positive and negative experimental results, including the limitations of the evaluated system.

**DOI:** [10.5281/zenodo.24668756](https://doi.org/10.5281/zenodo.24668756)

---

## Engineering Interests

- AI systems and agent infrastructure
- Agent execution integrity and verification
- Reinforcement learning environments and evaluation
- Reward hacking and requirement-based testing
- Runtime isolation and reproducibility
- Cryptographic evidence and provenance
- Distributed systems and developer infrastructure
- Model Context Protocol and agent tooling

## Engineering Principles

- Observed success is not proof of correctness.
- Authority must remain separate from untrusted execution.
- A reproducible finding is stronger than an unsupported assertion.
- Cryptographic integrity does not establish semantic truth.
- Unknown and unsupported outcomes must remain explicit.
- Engineering claims should remain traceable to evidence.

---

## Contact

- **Website:** [ontral.dev](https://ontral.dev)
- **Organization:** [Ontral AI](https://github.com/Ontral-AI)
- **Email:** [prathyuushraj@gmail.com](mailto:prathyuushraj@gmail.com)

---

*Reward is not proof. Evidence must survive examination.*
