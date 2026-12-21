# AI Curator documentation

**Proposed v0.7.1 • goal-oriented ticket resolution**

Read the [original vision](ai-curator.md) for the goal and autonomy levels. See the [integration plan](integration-plan.md) for the inspected revisions, example exchange and rollout. The [functional specification](specification.md) defines the proposed pilot behavior. The host’s active Vault rules and operator instructions remain authoritative.

| Document | Use it to answer |
|---|---|
| [Phase 0 review](phase-0-review.md) | Which nine findings prompted v0.7? |
| [v0.7 acceptance review](phase-0-acceptance-v0.7.md) | Which six corrections are tracked in the [current register](assessment_gaps.md#acceptance-corrections)? |
| [Pilot contract](pilot-contract.md) | Which provider, authority, read budget and delivery evidence does each step require? |
| [Upstream changes](upstream-changes.md) | What must Vault, the host, Worklog and the ingester support? |
| [Design](design.md) | When can an agent select an answer, ask for confirmation or ask an open question? |
| [Architecture](architecture.md) | Where do the trust boundaries, adapters and failure paths sit? |
| [Specification](specification.md) | Which fields, outcomes and acceptance cases must a caller handle? |
| [Integration plan](integration-plan.md) | What exists upstream and how would we verify the integration? |
| [Memory Ingester assessment](ai-memory-ingestion-assessment.md) | Which retrieval capabilities have source evidence and which still need tests? |
| [Gap assessment](assessment_gaps.md) | Which earlier gaps are addressed in the design and which still block rollout? |
| [Implementation plan](implementation-plan.md) | How do we test autonomous progress, recovery, escalation and completion? |
| [Integration drift](integration_drift.md) | How did the design evolve from question answering to goal completion? |
| [Agent instructions](AGENTS.md) | Which constraints apply to future changes? |

## Architecture stabilization

The [v0.5 assessment](assessment_gaps_v0.5.md) is the original issue list. The [current gap register](assessment_gaps.md) maps it to decisions and outstanding tests. The following documents consolidate the operational specifications proposed in that review.

| Document | Scope |
|---|---|
| [Runtime architecture](runtime-architecture.md) | Concrete host, adapters, state ownership and revision comparison |
| [Goal lifecycle](goal-lifecycle.md) | Intake, acceptance normalization, durable states and escalation |
| [Execution semantics](execution-semantics.md) | Events, checkpoints, leases, operations and bounded recovery |
| [Delegation registry](delegation-registry.md) | Guidance, authorization, consumption, revocation and restoration |
| [Capability catalog](capability-catalog.md) | Provider discovery and bounded context acquisition |
| [Evidence model](evidence-model.md) | Provenance, conflict coverage and transitive proof invalidation |
| [Operations](operations.md) | Configuration, deployment, observability, feedback, evaluation, migration and rollback |

## Reading the contracts

The host is the proposed local AI Curator Runtime. Use the [goal contract](specification.md#goal-contract) for new integrations. Goal v1 embeds decision v3 for an emerging choice. The older [ticket decision v2](specification.md#input-and-output) remains a compatibility path with stricter inputs. Neither version changes the Worklog state schema.

The [delivery plan](implementation-plan.md) targets L3 goal-directed operation and a bounded L4 end-to-end trial. L0–L2 remain available. No deployed autonomy is claimed. The vision is preserved verbatim, including its illustrative YAML and historical v0.4 comparison. The specification governs when the examples differ.
