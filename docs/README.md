# AI Curator documentation

**Proposed v0.4 • local, single-operator resolver**

Start with the [integration plan](integration-plan.md) for the inspected revisions, example exchange and rollout. The [functional specification](specification.md) defines the proposed pilot behavior. The host’s active Vault rules and operator instructions remain authoritative.

| Document | Use it to answer |
|---|---|
| [Design](design.md) | When can an agent select an answer, ask for confirmation or ask an open question? |
| [Architecture](architecture.md) | Where do the trust boundaries, adapters and failure paths sit? |
| [Specification](specification.md) | Which fields, outcomes and acceptance cases must a caller handle? |
| [Integration plan](integration-plan.md) | What exists upstream and how would we verify the integration? |
| [Memory Ingester assessment](ai-memory-ingestion-assessment.md) | Which retrieval capabilities have source evidence and which still need tests? |
| [Gap assessment](assessment_gaps.md) | Which earlier gaps are addressed in the design and which still block rollout? |
| [Implementation plan](implementation-plan.md) | How do we deliver and test automatic resolution in the initial release? |
| [Integration drift](integration_drift.md) | What changed from confirmation-only behavior? |
| [Agent instructions](AGENTS.md) | Which constraints apply to future changes? |

## Initial release

Curator reads a live decision, checks historical evidence and evaluates [explicit delegation](specification.md#automatic-eligibility). The agent can use an eligible answer without asking again. Confirmation remains the default until the operator enables automatic resolution under an approved Vault policy. No branch authorizes execution or modifies upstream state.

The [delivery stages](integration-plan.md#delivery-and-acceptance) include grant verification, replay and a controlled automatic pilot. Source review has established the retrieval and state interfaces. The proposed policy and grant integration still require verification.
