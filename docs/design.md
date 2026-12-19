# AI Curator system design

**v0.4 • proposed initial release**

## Operator problem

An agent should avoid asking the same low-risk question when the operator has already delegated the precise choice. For example, an approved report format can be selected automatically. A proposal without delegation still needs confirmation. When evidence conflicts, the useful response is a focused question.

For example, D7 proposes staging. A newer ticket turn mentions a sandbox. If the two sources describe incompatible targets for the same test, show the discrepancy and ask which target applies. A more recent mention alone does not establish a change of decision.

## Authority and scope

| Input | What it establishes | Limit |
|---|---|---|
| Active Vault rules and current operator instructions | Permitted behavior, session mode and constraints | Advice cannot change those rules or satisfy a Write Gate |
| Worklog state show | Current ticket, decision status, recorded proposal and blockers | Stored governance mode cannot grant session permissions |
| Memory Ingester ticket rows | Historical evidence, provenance, source freshness and possible disagreement | Rank, authority labels and prior answers cannot grant approval |
| Operator delegation | Exact choice the agent may make under current Vault policy | Cannot authorize writes, change mode or clear blockers |
| Curator response | An attributed answer, proposal or question | Only verified automatic selection skips a prompt |

Use one trusted workspace and one explicit ticket and decision per request. Match repository local directory names and service catalog IDs against live state. Verify environment and workflow against trusted current context. Never guess a target from a branch, ticket name, retrieval score or a similar service.

## Ticket decision lifecycle

Worklog owns the lifecycle. Curator reads it without adding states or copying records into a second store.

- **Open** means Worklog has no recorded resolution. An explicit current `proposed_answer` may be confirmed by the operator or selected under verified delegation. If the proposal is absent, ask without inventing one. Answer selection leaves the Worklog item open.
- **Resolved** records a ticket-specific answer. It can explain history and cannot be promoted by the advisor.
- **Superseded** excludes the decision from advice. A different decision requires its own identity and scope.

Preserve `stops`, `waiting_on`, blockers and the ticket’s `waiting_decision` lifecycle. Re-read state before presenting advice. Discard changed results and let the host reconcile them. Whether the agent selects a delegated answer or the operator replies, existing Vault and Worklog procedures govern any recording or execution.

## Interaction design

The active Vault mode limits what the host may show. RESEARCH permits observations and questions. INNOVATE permits possibilities within its rules. PLAN can show a supported existing proposal. EXECUTE cannot use an answer to expand an approved plan. If the active mode does not permit a proposal, ask without recommending one.

Default to a neutral question when risk or applicability is unclear. Permission requests return to the host. A high-impact technical choice needs manual treatment even when previous tickets agree. The [resolution table](specification.md#resolution-order) defines precedence when multiple conditions apply.

## Delegated choice

In the first release the operator can preapprove a particular informational choice through a separate trusted register. This is a proposed host integration. Curator reads the current grant and never creates one from a conversation. A grant covers an exact ticket decision and answer, so an edited proposal or a similar question on another ticket cannot inherit it.

- **Automatic** — after [all checks](specification.md#automatic-eligibility) pass, the agent uses the same answer it would have received from the operator. The host records why it skipped the question and lets the operator inspect and revoke the grant.
- **Confirmation** — the host presents the safe current proposal when delegation is absent or confirmation is required. A yes applies to this request only.
- **Manual** — an uncertain or sensitive choice stays with the operator. Explain conflicts and ask a neutral question. Return permission requests to the existing approval process.

The host can immediately switch to confirmation without disabling retrieval. Track avoided prompts alongside incorrect automatic choices, overrides and failure rates. Validate release policy and time-correct replay before enabling automatic use.

## Deferred design

Candidate extraction, learned profiles, broad cross-ticket grants, decision graphs, proactive preparation, continuous drift monitoring and general-purpose replay tooling remain separate proposals. The initial release includes the narrow grant lifecycle, live rechecks and release replay tests. See the [gap assessment](assessment_gaps.md).
