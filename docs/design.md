# AI Curator — System Design
Version: 0.2 · Status: Proposed

## Problem and objective
Agents repeatedly interrupt the operator with clarification questions already answered in earlier workloads. AI Curator retrieves prior decisions through Jester, checks whether they apply *now*, and either answers, recommends, or abstains.

## Design principles
1. Decision memory is structured, scoped, versioned knowledge, not a transcript summary.
2. Explicit current instructions and mandatory policies override historical preferences.
3. Retrieval and decision authority are separate.
4. Every applied decision is explainable through evidence and conditions.
5. Incorrect automation is costlier than a clarification.
6. Learning and runtime have separate permissions.

## Knowledge types
- **Decision:** selected approach and conditions.
- **Preference:** reusable tendency, never absolute policy.
- **Policy:** mandatory constraint from an authorized source.
- **Convention:** team or repository standard.
- **Context:** descriptive fact, possibly stale.
- **One-time approval:** permission only for its original action and scope.

## Decision lifecycle
`OBSERVED → EXTRACTED → CANDIDATE → VALIDATED → APPROVED → ACTIVE → SUPERSEDED / REVOKED / EXPIRED`

Only approved, active, context-compatible decisions may qualify for autonomous reuse. Approval for the current instance does not promote reusable knowledge.

## Decision Approval Gate
- `auto`: choose an approved, applicable, low-risk answer and continue if policy permits.
- `confirm`: select and explain a recommendation; wait for operator confirmation.
- `manual`: present evidence and alternatives; operator chooses.
- `force_confirmation: true` overrides `auto`.
- Effective policy uses mandatory safety constraints first, then explicit runtime overrides, workload/incident/workflow settings, and defaults.
- Approval scope: `CURRENT_INSTANCE`, `CURRENT_WORKLOAD`, or separately approved `REUSABLE_DECISION`.
- Decision selection never authorizes external writes or bypasses execution gates.

## Innovation: context-aware decision fingerprinting
Normalize recurring question intent plus domain, service, repository, environment, workflow, and relevant constraints. Use fingerprints to improve candidate retrieval and deduplication, **not** as proof that two decisions are interchangeable. Version fingerprint rules and preserve the original question.

## Innovation: decision graph
Represent `depends_on`, `supersedes`, `conflicts_with`, and `conditioned_by` relationships. Check dependency validity and conflict resolution before auto-application. Start with relational links rather than a graph database.

## Innovation: proactive clarification prevention
At workload initialization, inspect context for likely recurring decisions (repository ownership, test strategy, deployment conventions). Prepare evidence-backed answers before Cursor asks. Do not proactively authorize actions or silently fill high-impact unknowns.

## Innovation: decision drift detection
Revalidate decisions when repository ownership, service architecture, policies, or environment metadata change. Mark potentially stale decisions `REVIEW_REQUIRED` and exclude them from auto-application until validated. Record trigger and evidence.

## Innovation: operator decision profile
Aggregate approved preferences by domain and scope; avoid inferring universal preferences from isolated examples. Provide an inspectable, correctable view. A profile is guidance, never a substitute for explicit conditions or policy.

## Innovation: historical simulation and replay
Replay previously answered questions against frozen knowledge snapshots. Compare predicted outcomes with historical operator choices; evaluate both correct answers and appropriate abstentions. Avoid leakage from future decisions into earlier replay points.

## Evaluation and confidence
Track match relevance, applicability, evidence quality, risk, and conflicts separately. Retrieval similarity and reranker scores are not calibrated confidence probabilities. Evaluate auto-answer precision, false auto-application rate, override rate, clarification reduction, retrieval recall, and latency, segmented by question category and risk.

## Non-goals
Not a replacement for Jester, a generic chatbot, a production authorization service, or an agent execution framework.

## Open questions
- What API, schema, metadata filters, and write operations does Jester actually support?
- What exact event or hook lets Cursor call Curator before a clarification?
- Which Worklog configuration files and approval mechanisms already exist?
- What is the operator review interface and source retention policy?
