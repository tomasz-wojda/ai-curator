# AI Curator system design

**v0.7.1 • goal-oriented autonomous ticket resolution**

## Operator problem

An operator wants to assign an outcome once and receive a verified result. An agent that answers one clarification but stalls on the next missing fact has only solved part of that problem. Curator therefore evaluates the entire remaining workload after each meaningful event. Read the [original vision](ai-curator.md) alongside the [goal contract](specification.md#goal-contract).

## Levels of autonomy

| Level | Behavior | Example |
|---|---|---|
| L0 Manual | Operator chooses steps | Ask which investigation to pursue |
| L1 Advisory | Present evidence and proposals | Explain why two sources disagree |
| L2 Delegated | Select a verified preapproved answer | Use an approved report format |
| L3 Goal-directed | Plan dependencies, recover and continue within scope | Inspect local evidence while a remote check is unavailable |
| L4 End-to-end | Carry an eligible goal through verification without routine intervention | Produce an evidence-backed diagnostic report without another prompt |

The effective level is capped by operator instructions, live Vault mode, enabled host capabilities, goal policy and step-specific authority. L4 describes a workload outcome within those limits. No level grants write access. The v0.7.1 target is L3 with one bounded L4 demonstration. Arbitrary production tickets may still require explicit intervention.

## Resolve the type of gap first

For the [first pilot](pilot-contract.md), show an incomplete assignment as a draft with one pending question and remaining discovery limits. Show an activated goal only after scope, permission, plan and verification costs are bound. An expired or declined draft cannot dispatch.

For a ticket decision, present only a verified open proposal. For a host-bound intermediate choice, display the reviewed rule or explicit instruction together with independent support. Incomplete authoritative coverage permits a question without a suggested answer. Keep unavailable sources distinct from a healthy search with no match.

Show a reserved choice as pending. After [finalization](delegation-registry.md#consumption-protocol), distinguish consumed, released and uncertain delivery. Reconcile an unknown release before further use. Show report delivery separately from completion. If the bridge cannot independently confirm the message, keep C2 open and explain the missing observation.

Start with [intake and normalization](goal-lifecycle.md#intake). Classify missing inputs by the authority needed to resolve them. When several categories apply, enforce every applicable restriction before selecting a step.

| Category | Authority and stopping rule |
|---|---|
| Factual | Verify a current authoritative observation through [bounded acquisition](capability-catalog.md#context-acquisition). Missing evidence remains unknown |
| Technical | An agent can choose an existing utility when the approved plan, repository rules and mode explicitly allow that discretion. Cite the applicable convention and test. Material changes, competing conventions or unapproved discretion require review |
| Preference | Use reviewed guidance for proposals and a scoped current delegation for automatic selection |
| Business | Preserve explicit criteria and ask the operator about material ambiguity |
| Governance | Evaluate current Vault policy. Do not infer exceptions from past behavior |
| Authorization | Require actual permission for the operation. Route a request to grant it through the existing approval process |
| Irreversible | Require the applicable explicit approval, verification and recovery controls. Never replay an uncertain effect |

Facts and authorized routine technical choices use NEXT_STEP. They are not reusable preference grants. Without a documented permission for technical discretion, the current Vault restriction on independent choices still applies. Any write passes the normal gate. See the [registry](delegation-registry.md) for the distinction between discovering guidance and using delegated authority.

## What to do before asking

1. **Identify the missing input.** Separate a fact, a choice, an authorization and a change to the goal. Resolve repository ownership from a current catalog or inspected repository. Never guess a business requirement from memory.
2. **Look ahead.** At intake and after changes, identify future dependencies, cheap permitted reads, expiring evidence and missing checks. Prepare likely answers without consuming a grant or authorizing a future action.
3. **Resolve a choice.** Use an open Worklog decision when one exists. A host-bound intermediate gap may instead carry a verified proposal from an approved preference. Apply the [decision v3 rules](specification.md#decision-v3) and preserve current instructions.
4. **Keep moving.** Put a blocked branch aside, including its dependants. Work on another criterion when it shares no conflicting resources or unresolved approval. Do not keep polling or repeat a failed approach without new information.
5. **Recover or escalate.** Retry transient safe reads within budget. A failed test needs diagnosis. A fix that changes the approved plan returns through the existing planning process. Escalate immediately when policy requires it. Otherwise combine unresolved decisions once progress stops.
6. **Prove completion.** Revisit the original criteria, verify current evidence and distinguish delivered work from the state of external systems.

## Worked example

A ticket asks for the cause of a failing build and a report grouped by service. The host can inspect repository files and build logs. It cannot change a pipeline. The first log fetch times out. Curator schedules a bounded retry and selects the independent repository check. A scoped rule supplies the report format without a ticket-specific decision. After the retry succeeds, the agent links the failing job to a mismatched runtime and cites both sources.

The [two-response trial](pilot-contract.md#governed-response-sequence) requires one authenticated assignment, distinct report and completion identities, and independent readback. A retry preserves each original ID. A lost acknowledgement triggers reconciliation. An extra hook response counts as an additional turn. A failed notice leaves the verified report intact and fails the trial.

If the goal was diagnosis, the report and verified cause can satisfy it. If the goal also required a fix, passing regression tests or deployment, those criteria remain open. The agent can prepare a plan while waiting for permission. It cannot silently redefine the goal as diagnosis.

## Authority and scope

| Input | What it establishes | Limit |
|---|---|---|
| Active Vault rules and current operator instructions | Permitted behavior, session mode and constraints | Advice cannot change those rules or satisfy a Write Gate |
| Worklog state show | Current ticket, decision status, recorded proposal and blockers | Stored governance mode cannot grant session permissions |
| Memory Ingester ticket rows | Historical evidence, provenance, source freshness and possible disagreement | Rank, authority labels and prior answers cannot grant approval |
| Operator delegation | Exact choice the agent may make under current Vault policy | Cannot authorize writes, change mode or clear blockers |
| Curator response | An attributed answer, proposal or question | Only verified automatic selection skips a prompt |

Bind each goal to one workspace and ticket. Both v2 and ticket-origin v3 require the actual decision ID. An intermediate v3 gap uses its host identity instead. Match repository local directory names and service catalog IDs against live state. Verify environment and workflow against trusted current context. Never guess a target from a branch, ticket name, retrieval score or a similar service.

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

In the legacy v2 path the operator can preapprove a particular informational choice through a separate trusted register. This is a proposed host integration. Curator reads the current grant and never creates one from a conversation. A v2 grant covers an exact ticket decision and answer, so an edited proposal or a similar question on another ticket cannot inherit it.

- **Automatic** — after [all checks](specification.md#automatic-eligibility) pass, the agent uses the same answer it would have received from the operator. The host records why it skipped the question and lets the operator inspect and revoke the grant.
- **Confirmation** — the host presents the safe current proposal when delegation is absent or confirmation is required. A yes applies to this request only.
- **Manual** — an uncertain or sensitive choice stays with the operator. Explain conflicts and ask a neutral question. Return permission requests to the existing approval process.

The host can immediately switch to confirmation without disabling retrieval. Track avoided prompts alongside incorrect automatic choices, overrides and failure rates. Validate release policy and time-correct replay before enabling automatic use.

## Cross-ticket reuse

Decision v3 adds an explicit repository, service or workflow rule. For example, an approved workflow rule can select Windows CMD for a Git handoff across matching tickets. It cannot run the commands. Reuse the reviewed preference and its exact answer, never a foreign ticket’s raw evidence or permission. Current scope and independent evidence must support the choice. A conflicting instruction cancels automatic use.

## Deferred design

The [feedback event](operations.md#observability-and-feedback) records interventions for review. Automatic promotion from transcripts, unrestricted global preferences, open-ended retries, unattended mode changes and a general-purpose learning service remain deferred. The v0.7.1 dependency graph represents work steps, not a persistent graph of inferred preferences.
