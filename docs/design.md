# AI Curator system design

**v0.3 • proposed advisory pilot**

## Operator problem

An agent may find an open decision, a proposed answer in ticket state and a later conversation that calls the proposal into question. The useful response is a focused question with enough evidence for the operator to decide. The pilot measures whether that context improves clarification while preserving the operator’s authority.

For example, D7 proposes staging. A newer ticket turn mentions a sandbox. If the two sources describe incompatible targets for the same test, show the discrepancy and ask which target applies. A more recent mention alone does not establish a change of decision.

## Authority and scope

| Input | What it establishes | Limit |
|---|---|---|
| Active Vault rules and current operator instructions | Permitted behavior, session mode and constraints | Advice cannot change those rules or satisfy a Write Gate |
| Worklog state show | Current ticket, decision status, recorded proposal and blockers | Stored governance mode cannot grant session permissions |
| Memory Ingester ticket rows | Historical evidence, provenance, source freshness and possible disagreement | Rank, authority labels and prior answers cannot grant approval |
| Curator response | A reasoned question or attributed proposal | The host still asks the operator |

Use one trusted workspace and one explicit ticket and decision per request. Match repository local directory names and service catalog IDs against live state. Verify environment and workflow against trusted current context. Never guess a target from a branch, ticket name, retrieval score or a similar service.

## Ticket decision lifecycle

Worklog owns the lifecycle. Curator reads it without adding states or copying records into a second store.

- **Open** means the operator still needs to decide. Only an explicit current `proposed_answer` can be offered for confirmation when all checks pass. An absent proposal is normal.
- **Resolved** records a ticket-specific answer. It can explain history and cannot be promoted by the advisor.
- **Superseded** excludes the decision from advice. A different decision requires its own identity and scope.

Preserve `stops`, `waiting_on`, blockers and the ticket’s `waiting_decision` lifecycle. Re-read state before presenting advice. Discard changed results and let the host reconcile them. After the operator replies, existing Vault and Worklog procedures govern any recording or execution.

## Interaction design

The active Vault mode limits what the host may show. RESEARCH permits observations and questions. INNOVATE permits possibilities within its rules. PLAN can show a supported existing proposal. EXECUTE cannot use an answer to expand an approved plan. If the active mode does not permit a proposal, ask without recommending one.

Default to a neutral question when risk or applicability is unclear. Permission requests return to the host. A high-impact technical choice needs manual treatment even when previous tickets agree. The [resolution table](specification.md#resolution-order) defines precedence when multiple conditions apply.

## Deferred design

The v0.2 reusable knowledge lifecycle, decision fingerprints, graph, proactive preparation, drift monitoring and operator profiles remain research ideas. The pilot has no learning pipeline or reusable approval store. If pursued later, define a single registry with explicit reviewer authority, scope, validity, supersession, dependency and immediate revocation checks. Separate approval of knowledge from authorization to act.

Evaluate citation accuracy, inappropriate suggestions, operator corrections and latency first. Future automation would also require a Vault policy change, time-correct historical replay, agreed eligibility thresholds and rollback. See the [gap assessment](assessment_gaps.md).
