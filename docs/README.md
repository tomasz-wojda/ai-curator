# AI Curator documentation

**Proposed v0.3 • local, single-operator, read-only pilot**

Start with the [integration plan](integration-plan.md) for the inspected revisions, example exchange and rollout. The [functional specification](specification.md) defines the proposed pilot behavior. The host’s active Vault rules and operator instructions remain authoritative.

| Document | Use it to answer |
|---|---|
| [Design](design.md) | When should the agent present a proposal or ask an open question? |
| [Architecture](architecture.md) | Where do the trust boundaries, adapters and failure paths sit? |
| [Specification](specification.md) | Which fields, outcomes and acceptance cases must a caller handle? |
| [Integration plan](integration-plan.md) | What exists upstream and how would we verify the integration? |
| [Memory Ingester assessment](ai-memory-ingestion-assessment.md) | Which retrieval capabilities have source evidence and which still need tests? |
| [Gap assessment](assessment_gaps.md) | Which earlier gaps are addressed in the design and which still block rollout? |
| [Agent instructions](AGENTS.md) | Which constraints apply to future changes? |

## Pilot boundaries

The initial caller would explicitly request advice for one ticket and decision. Worklog supplies live state. Memory Ingester supplies historical context. The caller asks the operator and follows existing Vault procedures. No automatic answer, background hook, knowledge promotion or upstream change is required.

The [delivery stages](integration-plan.md#delivery-and-acceptance) begin with synthetic contract fixtures. Runtime compatibility and performance remain unverified. The original v0.2 design and assessments are preserved in Git at `e5f1853`.
