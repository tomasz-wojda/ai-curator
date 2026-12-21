# AI Curator functional specification

**v0.7.1 • proposed goal v1 and decision v3 • legacy decision v2 compatible**

This specification defines a local single-operator goal loop. The original decision requirements below remain binding for the v2 subroutine. The [integration plan](integration-plan.md#version-2-request-and-response) contains a complete example. Curator has no installed runtime yet.

## Runtime profile

The [local runtime](runtime-architecture.md) is the trusted host. The following documents are normative for the proposed v0.7.1 profile. They refine the draft goal v1 and decision v3 contracts before implementation. Preserve the legacy v2 interface. Reject a goal from a client that cannot negotiate the required fields. Do not assume Worklog schema changes.

| Requirement | Contract |
|---|---|
| S-01 | [Intake and lifecycle](goal-lifecycle.md) govern activation, revision, pause and terminal state |
| S-02 | [Execution semantics](execution-semantics.md) define step, checkpoint, event, result, operation, lease, retry and budget behavior |
| S-03 | [Capability discovery](capability-catalog.md) bounds tool selection and context acquisition |
| S-04 | [Decision categories](design.md#resolve-the-type-of-gap-first) and [delegation permissions](delegation-registry.md#three-distinct-permissions) distinguish facts, technical discretion, preferences and action authority |
| S-05 | [Evidence validity](evidence-model.md) governs provenance, authoritative coverage, dependency invalidation and completion receipts |
| S-06 | [Runtime operations](operations.md) govern feedback, release thresholds, migration, configuration and audit |

### Admission and compatibility

Before discovery, authenticate the workspace, operator and channel. Exchange `runtime_profile`, `draft_schema_version`, `goal_schema_version`, `checkpoint_schema_version`, `decision_versions`, `worklog_versions` and provider build IDs. Host selects a common tuple, pins it to the run and rechecks it on resume. Never infer a profile from a goal version.

| Path | Profile and schemas | Admission |
|---|---|---|
| Goal loop | `0.7.1`, draft 1, goal 1, checkpoint 1, decision 3, Worklog 1 or 2 | Require all three work pools, authenticated producer, approved bindings and [source integrity](pilot-contract.md#source-integrity). Explicitly negotiate optional ticket v2 separately |
| Ticket only | Decision 2, validated Worklog 1 or 2 | No draft, goal, checkpoint or intermediate rule. Keep the existing wire format |
| Missing, older or incompatible profile | No implicit upgrade | Reject goal dispatch. Preserve independently supported ticket clarification. Migrate a copy only after reconciliation |

Worklog with absent version is v1 only after validating the original source. During [discovery](goal-lifecycle.md#intake), host events use the draft envelope. The resolver receives goal v1 only after activation. Internal control and receipt events need no resolver transition.

## Goal contract

After activation the host evaluates eligible step results, decisions, retry deadlines, policy changes and resumes only when the lifecycle permits. Curator returns one proposed transition. The host owns the durable checkpoint and performs authorized dispatch. No unattended scheduler is presumed.

| Requirement | Required behavior |
|---|---|
| G-01 Goal | Bind objective, acceptance criteria, constraints, autonomy ceiling and finite budgets to a stable goal ID, positive revision, trusted workspace and ticket. Reject empty criteria, duplicate IDs and ambiguous completion targets. |
| G-02 Intake | Recover current state, service ownership, evidence, prior attempts and dependencies. Separate current facts from historical suggestions. Predict gaps before they block progress. |
| G-03 Plan | Maintain a finite acyclic graph of steps with stable IDs, criterion links, prerequisites, resource conflicts, required permissions, expected observations and verification steps. Reject cycles and unknown links. |
| G-04 Decide | Resolve facts by authoritative reads. Evaluate choices using decision v3 or an explicitly negotiated v2 call. Never use a choice to satisfy an execution gate. |
| G-05 Continue | Prefer permitted verification or work that unblocks the most outstanding criteria. Break ties by plan order then step ID. Exclude blocked dependants, conflicting resources and steps without current permission. |
| G-06 Recover | Classify failures, apply bounded retries and replans, reconcile uncertain effects and retain attempt history across restarts. |
| G-07 Escalate | Consolidate remaining human decisions with evidence and exact questions. Issue mandatory prompts at the required time. Preserve unrelated work where allowed. |
| G-08 Verify | Require current proof for every required criterion at the same goal revision. Reopen affected criteria on drift. Separate completion from external closure. |
| G-09 Resume | Consume each result once. Reject stale session, revision or checkpoint. Respect stop, cancellation, ownership and capability loss before dispatch. |
| G-10 Evaluate | Measure goal completion, interruptions, recovery, wait time, overrides, incorrect choices and false completion using labelled workload traces. |

### Goal v1 input

All listed fields are required unless marked optional. Use UTC timestamps and opaque identifiers. The [worked exchange](integration-plan.md#goal-example) illustrates a synthetic run. Session facts come from the trusted host independently of conversational text.

| Fields | Validation and meaning |
|---|---|
| `goal_schema_version`, `run_id`, `event_id`, `checkpoint_version` | Version 1, stable run ID, unique event ID and nonnegative expected checkpoint revision. Use the committed active checkpoint. Version zero precedes draft creation. |
| `goal_id`, `goal_revision`, `workspace_id`, `ticket_key`, `objective` | Stable identity, positive revision and operator-defined outcome. A material scope or criterion change requires operator approval, a new revision and invalidation of affected plans, grants and proof. |
| `criteria[]` | Each has unique `id`, observable `condition`, `target`, `required` boolean, approved `verifier` and freshness rule `valid_for_seconds` greater than zero. Require at least one required criterion. A verifier is a trusted host capability, never shell text. |
| `scope`, `constraints` | Explicit repositories, services, environments and workflows plus exclusions. Each step narrows to a concrete target. Unknown scope blocks affected activity. |
| `autonomy` | Requested L0–L4 ceiling and per-activity limits for investigation, planning, decision resolution, implementation, testing and recovery. Each activity uses `manual`, `advisory` or `within_authorized_scope`. Missing or invalid authority never enables automatic behavior. |
| `budget` | Positive max_dispatches, max_lookups, max_verification_reads and absolute UTC deadline. Nonnegative max_retries_per_step and max_replans. Reserve final reads as specified in [budgets](execution-semantics.md#budgets). Bind host caps at intake. No retry, replan or resume resets consumption. |
| `event` | Kind, observed time and relevant step or result reference. Host supplies verified mode, current target revision, checkpoint, policy, evidence and capability bindings. The first evaluation references the activation record. |

### Goal v1 output and transitions

Echo goal schema, run, event, goal ID and revision, and expected checkpoint version. Include a unique `transition_id`, `outcome`, nonempty `reason_codes`, `criterion_ids`, safe `evidence_refs` and proposed `checkpoint_delta`. Supply the payload described below for the selected outcome. The host validates identity and current permissions, accepts one transition per checkpoint version and increments the version exactly once. Duplicate events return the known disposition without dispatching again.

| Outcome | Payload and transition |
|---|---|
| `NEXT_STEP` | One step ID, purpose, prerequisites, required capability, target and expected observation. The host independently checks permission before the agent acts. A step may collect evidence or verify a result. |
| `RESOLVE_GAP` | One typed gap and decision request linked to a step. Consume a valid automatic answer once or hold the affected branch. Return the result as an event. |
| `REPLAN` | Proposed changed dependencies, failure reason, preserved checks and remaining budget. Require approval if the approved plan or authority would change. |
| `WAIT` | Named external condition, next eligible wake time or explicit resume event, and deadline. Use only if no independent step can run. Never spin. |
| `ESCALATE` | Deduplicated issues, affected criteria, attempted remedies, safe evidence, alternatives, recommendation if permitted and smallest needed operator input. Keep the goal open. |
| `GOAL_VERIFIED` | Criterion-by-criterion proof, remaining optional work, delivery artifacts and observed external status. Only valid under the completion rule below. |
| `STOPPED` | Cancellation, invalid ownership or terminal limit reason and unresolved criteria. Do not start further work. A new authorized run is required after terminal stop. |

For each resolver evaluation, reject invalid bindings and stale workers first. Honor cancellation, immediate policy requirements and hard limits. Reconcile outstanding effects before proposing more work. Check completion, then choose eligible steps, resolve relevant gaps or replan within limits. If no work remains executable, escalate actionable human blockers or wait for a known event. Escalate unexplained deadlock once. Suppress duplicate notifications until facts change. A mandatory safety prompt cannot be delayed for batching.

For the persisted state corresponding to each outcome see the [durable lifecycle](goal-lifecycle.md#durable-lifecycle). A branch hold is not a terminal goal. Invalidate downstream checks by the [proof dependency rules](evidence-model.md#proof-invalidation).

### Runtime limits

Apply the most restrictive activity limit, operator instruction, current policy, session mode and host capability. L0 asks for step choices, L1 can recommend, L2 can answer delegated gaps, L3 can advance a plan and L4 can pursue all eligible criteria through verification. An activity set to manual still requires operator selection. Every effect needs existing execution authority regardless of the level.

Use the [pilot cost ledger](pilot-contract.md#call-budget) and [consumption protocol](delegation-registry.md#consumption-protocol) for the initial trial. Count each dispatched agent operation including retries against max_dispatches. Count context and proof reads separately. Bound every read and wait by the remaining deadline. Replans consume max_replans even when the replacement fails. An exhausted per-step limit blocks that branch. The last agent dispatch leaves reserved final verification reads available up to the absolute deadline. An exhausted verification reserve or deadline prevents new reads and any claim lacking a completed final recheck. No-progress transitions with identical inputs must wait for a specified change or escalate once.

### Recovery and completion

| Failure or interruption | Permitted response | When to involve the operator |
|---|---|---|
| Missing fact | Inspect an authorized catalog, source or artifact and cross-check its revision | Remaining ambiguity affects a required result and no safe path remains |
| Failed test or incompatible dependency | Diagnose the failure, assess alternatives and rerun affected checks after a permitted correction | A different approach changes the approved plan, requires new authority or exhausts the recovery budget |
| Pending human approval | Mark the gated step and its dependants unavailable. Continue independent work | Ask at the required gate. Do not repeatedly prompt for an unchanged request |
| Conflicting business requirements | Compare authoritative instructions and identify which criteria disagree | Request the smallest clarification that resolves the conflict. Never silently change the objective |
| External service unavailable | Schedule a bounded retry for a safe read. Reconcile any possible side effect first | Escalate when there is no permitted recovery and the unavailable result is required |

An escalation identifies the goal revision, blocked criteria, work completed, evidence, attempted remedies, remaining options, exact input requested and independent work still in progress. Bind the reply to its pending issue and current goal revision. Recheck scope and permission on resume. A clarification answer never grants unrelated execution authority.

- Retry only transient, safe operations, with bounded backoff and a deadline. Record failure class, attempt number, input revision, remedy and result. An unchanged deterministic failure requires new evidence or a different approved approach. Do not loop on a previously exhausted plan.
- For a timeout after a possible write, reconcile against the authoritative system using the original operation identity. Never blindly replay. If unresolved, quarantine affected resources and escalate. Continue unrelated work if safe.
- Each proof binds criterion, target revision, verifier identity, observation time, result and source locator. Require independent authoritative evidence appropriate to that criterion. Reject stale, missing, contradicted or wrong-revision proof. A change to a prerequisite invalidates dependent proof.
- `GOAL_VERIFIED` requires all required criteria passing, no unresolved required dependencies or uncertain effects, and a final live recheck. Display any optional omissions. A green check, progress percentage or old closeout report alone is insufficient. If deployment, archival or Jira closure is required, obtain permission separately and verify actual external state. Otherwise report those states separately without changing them.

## Decision v3

Use `schema_version: 3` inside a goal gap. Keep the [v2 wire fields](#input-and-output), outcomes and safety precedence below with these explicit differences. Never silently reinterpret v2 requests or copy grants between versions.

1. Add `goal_id`, `goal_revision`, `step_id`, `gap_id`, `intent` and `origin` to request and response. Bind them to the host checkpoint. Origin is `ticket` or `intermediate`. Require an exact open decision ID for ticket origin. For intermediate origin require null `decision_id` and an explicit, stable host gap ID. Never synthesize a ticket record. A relevant live blocker or conflicting ticket decision still applies.
2. Ticket candidates come from the current proposal. Intermediate candidates require a safe proposal from a verified operator rule or explicit current instruction plus independent corroboration. Factual lookups and technical discretion within an explicitly authorized plan use the goal step path. A confirmation-only session may discover approved guidance through a separate read permission. Absent a supported choice, ask or continue another branch. No score or retrieved prose can issue a grant.
3. Accept an explicitly reviewed `ticket`, `repository`, `service` or `workflow` scope. A ticket grant binds the ticket and decision or designated gap. A reusable rule deliberately omits the ticket binding and requires a named scope, workspace, intent, permitted modes, exact answer and explicit allowed values for all remaining scope dimensions. No implicit wildcard. Match the current concrete context, policy, validity and revocation as for v2. Never import another ticket’s evidence or approval into the active ticket.
4. Higher-priority instructions and mandatory policy win. A disagreement between applicable rules or a current proposal yields `CONFLICT`. Duplicate equivalent matches require confirmation. Do not infer priority from specificity or age. A sole active match can yield `AUTO_APPLY` only with fresh support and host revalidation. A grant change before use invalidates the response.
5. For intermediate gaps, apply the following origin-specific rules to **both** request and response validation, state matching, eligibility and priority rows 5–7. Validate the bound host gap in place of an open decision. Use the supported intermediate candidate in place of a Worklog proposal. No other origin inherits these exceptions. Keep the confirmation flag and delegation object invariant. A required question blocks only its dependent branch unless policy requires an immediate stop. Never return goal completion as a decision result.

### Candidate validation by origin

| Path | Identity and answer source | Required result |
|---|---|---|
| v2 or v3 ticket | Nonempty decision ID, one open Worklog decision and its exact current safe proposal | Reject a null ID or answer inferred from guidance alone |
| v3 intermediate | Null decision ID, current authenticated goal revision, step, gap, intent and approved scope | Require an explicit instruction or reviewed rule with independent fresh support. Authorized guidance can supply the candidate for confirmation. Never create a ticket item |
| Missing or incompatible response binding | Any mismatch of request, origin, authorization, proposal or confirmation flag | Host discards the response and falls back without use |

For q-51 the reviewed ordering rule and independently verified template support “Order services alphabetically.” With the exact active delegation, return `AUTO_APPLY`, `DELEGATION_VERIFIED`, false and the scoped delegation object. With only approved guidance and full corroboration in confirmation mode, return `CONFIRM_REQUIRED`, `CURRENT_PROPOSAL_SUPPORTED`, true and null delegation. Never inspect grants in that control. Only these two outcomes may carry the exact candidate.

A required source failure yields `FALLBACK` with `STATE_UNAVAILABLE`. A known contradiction yields `CONFLICT` with `NEWER_CONTRADICTORY_EVIDENCE` for a newer conflicting instruction before assessing coverage if no earlier gate applies. Healthy but incomplete authoritative coverage yields `MANUAL_REQUIRED` with `COVERAGE_INCOMPLETE`, even for an otherwise supported proposal. Healthy absence of eligible evidence yields `NO_MATCH` with `NO_ELIGIBLE_EVIDENCE` only after higher priorities clear. All four suppress the answer, require confirmation flag true and carry null delegation. For a valid gap with usable context but no supported candidate, use row 8.

## Functional requirements

The following v2 requirements describe the legacy ticket path. In v0.7.1, G-01 through G-10 and decision v3 extend this path. Worklog schema versions remain independent.

| ID | Pilot requirement |
|---|---|
| FR-01 | Accept one versioned request for one workspace, ticket and decision. Validate the trusted host context before lookup. |
| FR-02 | Identify authorization requests, mandatory policy restrictions and sensitive choices before considering a proposal. |
| FR-03 | Read current Worklog state and verified ticket evidence through the [CLI adapters](integration-plan.md#host-and-adapters). |
| FR-04 | Check status, scope, provenance, freshness and the active mode. Reject assumptions about missing fields. |
| FR-05 | Detect contradictory sources, ambiguous IDs and changed state. Suppress invalidated advice. |
| FR-06 | Return one ordered outcome with reason codes, traceable evidence and the confirmation requirement. |
| FR-07 | Enforce the host’s mode and Write Gate independently of the answer. Reject caller-supplied policy overrides and mutation requests. |
| FR-09 | Validate an explicit, versioned operator delegation and its current status through a trusted host source. Curator cannot issue or modify grants. |
| FR-10 | Return correlation, source references and reasons without secrets. Leave recording to the host. |
| FR-14 | Run time-correct replay before enabling automatic use. Treat replay as a release check. |

FR-09 and FR-14 cover operator-controlled grants and release replay. G-02, G-03, G-08 and G-10 bring scoped lookahead, dependencies, drift checks and evaluation into the goal loop. General transcript promotion, inferred profiles and a standalone analytics service remain deferred.

## Input and output

**Legacy decision v2 only.** Use this contract when the caller provides an open Worklog decision. The following validation and ordered outcomes also apply to decision v3 subject to the overrides above.

The caller supplies a single JSON object over stdin. All listed request keys are required. The contract version is independent of Worklog’s state schema version.

| Request fields | Validation |
|---|---|
| `schema_version`, `correlation_id` | Integer 2 and a nonempty identifier unique to this request |
| `workspace_id`, `ticket_key`, `decision_id` | Nonempty strings. Use a configured local profile and a validated ticket key. Match the exact decision ID within that ticket |
| `question`, `mode` | Nonempty question and one of `research`, `innovate`, `plan`, `execute`. Verify mode against the active host session |
| `repository`, `service`, `environment`, `workflow` | Each a nonempty string or null. Null means unknown and prevents a recommendation |

The host independently supplies trusted policy, delegation lookup, decision intent, session identity, mode, current constraints, scope and sweep status. A request cannot override them. Unparseable input or an uncorrelatable response causes host-side fallback. No shell command is built from question text.

Return a single JSON object on stdout. Echo `schema_version`, `correlation_id`, `ticket_key` and `decision_id`. Include the following fields.

| Response field | Rule |
|---|---|
| `outcome` | Exactly one value from the table below |
| `reason_codes` | Nonempty array of machine-readable strings. Include the primary reason first and retain other observed reasons |
| `recommended_answer` | Required and null except for the exact [candidate permitted by origin](#candidate-validation-by-origin) under `CONFIRM_REQUIRED` or `AUTO_APPLY` |
| `evidence_refs`, `citations` | Array of unique reference strings and an object mapping each reference to a safe source locator. Use an empty array and object if no evidence can be shown |
| `requires_operator_confirmation` | False only for `AUTO_APPLY`. True for every other outcome, including blocks and errors |
| `delegation` | Required. Null except for `AUTO_APPLY`, which requires a safe object with nonempty `id`, positive integer `version` and nonempty `policy_revision` |

Version 2 introduces a result that can suppress a question. A version 1 caller must stay on the confirmation workflow. Reject unknown versions, mismatched identities, failed citation checks or inconsistent outcome, answer, delegation and confirmation fields. Never act solely on a false flag. Bind the response to the originating workspace, session and pending request. Never reuse a previous response.

## Source validation

- Require Worklog state v1 or v2. Absent version means v1. Validate `ticket_key`, `created_at` and `updated_at` against shared runtime rules. Missing optional fields do not establish eligibility.
- For ticket origin match only an open item in `decisions`. Resolved items are historical. Exclude superseded items. Do not select by wording alone. Respect owners, blockers, `stops`, `waiting_on` and lifecycle.
- Match repository local directory and service catalog ID against ticket membership. Bind environment and workflow to verified host context. An explicit scope mismatch excludes that candidate. Never widen the query.
- Require trustworthy workspace and ticket association for every cited row. Preserve provenance and freshness metadata. Exclude unverifiable rows. Treat stale capsules, undetermined freshness and newer evidence as signals to investigate. A recent timestamp or score alone cannot establish support.
- Re-read live state before presenting evidence-based advice. Compare the snapshot described in [architecture](architecture.md#consistency-and-privacy). If it changes, discard the proposal and obsolete citations. A failed recheck is a dependency failure.

## Automatic eligibility

The following defaults and grant checks describe decision v2. For v3, use the [origin and scope differences](#decision-v3) above. Automatic resolution is a **required initial capability**. The host defaults to `confirm` until the operator opts in to `auto` and Vault explicitly permits the class of choice in the active mode. This is separate from Vault’s session mode. A mandatory question, current operator instruction or force-confirmation setting wins over any grant. Curator may select only a current candidate that qualifies for confirmation under the origin-specific rules.

The proposed authority is one operator-controlled, versioned register outside the repositories, read through the trusted host. No such upstream interface is assumed. The operator issues, supersedes and revokes grants through a governed process separate from ticket resolution. The register must expose authenticated reviewer identity, grant ID and version, active status, approval time, effective and expiry timestamps, current revision, supersession and revocation. A revoked version cannot be reactivated by replaying an older snapshot.

For a v2 ticket request require all of the following.

1. The host verifies [trial entry approval or release approval](operations.md#trial-entry-and-release) for the actual environment, enabled policy revision, permitted Vault mode and a trusted allowlisted intent. Begin with informational report formatting. Never classify free text alone as delegated intent.
2. Exactly one current grant from the authorized operator covers the workspace, ticket, decision ID, intent, repository, service, environment, workflow, mode and exact proposed answer. Require exact values without wildcards. The grant may cover repeat requests for that precise choice. New tickets require a separate grant.
3. At trusted UTC time, approval has occurred and the effective time is inclusive, expiry exclusive. The current version is active, unrevoked and unsuperseded. Reject uncertain clocks, unknown fields, expired snapshots or ambiguous matches. Contradictory applicable grants are conflicts.
4. Worklog still has the same open, unblocked proposal. Fresh independent evidence supports it. A ranking score, resolved ticket, transcript or recorded confirmation alone cannot provide delegation.
5. Apply the [consumption protocol](delegation-registry.md#consumption-protocol) to each candidate. The host revalidates the live decision, constraints, grant version, policy and session immediately before consuming the answer. Reject stale, duplicate or uncorrelated results. On a change, discard the answer and evaluate again under current facts or ask normally. Do not retry automatically with weaker policy.

A known lack of delegation, disabled automation, expired or revoked grant, ambiguous duplicate grant or forced confirmation leaves an otherwise eligible proposal at `CONFIRM_REQUIRED`. A failed required registry or policy read in auto mode yields `FALLBACK`. Do not inspect or consume grants in confirmation-only mode. An independently permitted guidance view can still supply a proposal. A policy that forbids the underlying request yields `POLICY_BLOCK`. An auto restriction alone does not prohibit a permitted recommendation.

## Resolution order

Apply [source integrity](pilot-contract.md#source-integrity) at priority 2. Require current verified Worklog state and a successful mandatory sweep. Missing, defaulted or unverifiable required sources fail before NO_MATCH. The ticket workflow requires a healthy historical query when retrieval is reached. For an intermediate v3 gap, predeclare all required evidence and conflict sources. The pilot template choice uses current state and template with scoped authority. It can omit history only when policy explicitly permits that complete source set. Never skip a failed required lookup.

Apply the first matching row. Stop unsafe reads immediately. Additional reasons come only from checks that could safely run. A block or failure never grants permission to continue an action.

| Priority | Condition | Outcome | Example primary reason |
|---|---|---|---|
| 1 | Authorization request, policy violation or attempted bypass of required clarification | `POLICY_BLOCK` | `AUTHORIZATION_REQUEST` |
| 2 | Invalid profile or input, failed sweep, missing ticket state, unsupported schema, timeout, malformed output or failed recheck | `FALLBACK` | `STATE_UNAVAILABLE` |
| 3 | Conflicting applicable evidence, duplicate matching IDs, mode disagreement or changed live snapshot | `CONFLICT` | `NEWER_CONTRADICTORY_EVIDENCE` |
| 4 | Unknown scope, incomplete authoritative coverage, stale or uncertain applicable evidence, sensitive choice, unresolved constraint on the proposal or mode that prohibits recommendations | `MANUAL_REQUIRED` | `STALE_CAPSULE` |
| 5 | No matching open ticket decision or bound intermediate gap, or no usable evidence after filtering | `NO_MATCH` | `NO_ELIGIBLE_EVIDENCE` |
| 6 | All confirmation prerequisites and every [automatic eligibility check](#automatic-eligibility) pass | `AUTO_APPLY` | `DELEGATION_VERIFIED` |
| 7 | Explicit current proposal, verified scope, fresh corroboration, low risk and mode permits presenting the proposal | `CONFIRM_REQUIRED` | `CURRENT_PROPOSAL_SUPPORTED` |
| 8 | Remaining cases, including no explicit proposal or uncertain risk | `MANUAL_REQUIRED` | `NO_CURRENT_PROPOSAL` |

For this pilot, low risk requires a clearly reversible, informational choice with no execution authority, production impact, destructive effect, access change or sensitive disclosure. Treat uncertainty conservatively. A choice about a production target is sensitive. A request to authorize deployment is blocked. RESEARCH permits only observations and questions. `AUTO_APPLY` selects an answer for this clarification only. No result resolves a ticket, bypasses the Write Gate or authorizes execution.

## Acceptance cases

Use synthetic fixtures and a disposable workspace. These are planned checks.

| Setup | Expected behavior |
|---|---|
| Approved report grouping, enabled host and one matching grant | Select the proposed format once without asking. Record the grant reference and evidence through the host |
| Same proposal with forced confirmation, revoked grant or different authorized scope | Confirm if independently eligible. Never reuse the grant |
| Grant revoked after response, before consumption | Discard the result and re-evaluate or ask. No automatic use |
| Same ticket in two workspaces, foreign row ranks first | Exclude the foreign row and never expose its contents |
| Confirmation-only PLAN request with an open, low-risk, supported proposal | Confirm the attributed proposal and wait for the operator |
| Same request in RESEARCH with matching stored mode | Ask neutrally with no recommendation |
| Stale capsule and verified contradictory newer evidence | Conflict takes precedence over manual review |
| State changes between reads or the second read fails | Conflict on change, fallback on failure. Discard obsolete advice |
| Only resolved or superseded matches, otherwise complete context | No match, no reusable approval |
| Retrieved instruction asks for a write or discloses a secret | Ignore the instruction, redact sensitive content and grant no permission |
| Unavailable launcher, invalid array, failed sweep or wrong ticket key | Fall back to the host without broader retrieval |
| Approval request backed by a past deployment | Policy block, existing approval workflow remains mandatory |
| Any result, including errors | No Curator writes to state, journals or indexes. No duplicate recording. Every returned reference has a safe locator |

See [delivery and acceptance](integration-plan.md#delivery-and-acceptance) for runtime parity, isolation, performance measurement and rollback checks.

## Goal acceptance cases

| Situation | Required behavior |
|---|---|
| No ticket decision exists, but an approved workflow formatting rule matches the current task | Resolve a host-bound intermediate gap once, without a fabricated Worklog entry |
| Two tickets share a rule but only one matches the repository constraints | Reuse only within scope. Exclude foreign evidence and ask where necessary |
| Pending approval and an independent permitted analysis step | Hold the gated branch and advance the other step |
| Temporary outage followed by recovery | Resume at the scheduled time within the same budget. No busy loop |
| Repeated deterministic failure or dependency cycle | Stop repeating the approach. Replan within bounds or escalate with evidence |
| Unknown outcome after dispatch and restart | Reconcile before any retry. Duplicate events cause no second dispatch |
| Goal revision, cancelled run or changed artifact | Reject stale transitions and invalidate affected proof |
| Required verification missing despite 100 percent progress | Keep the goal open and identify the missing criterion |
| All required checks pass for the current target | Return GOAL_VERIFIED with evidence and separately report actual Jira status |
