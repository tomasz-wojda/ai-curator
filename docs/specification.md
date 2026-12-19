# AI Curator functional specification

**v0.4 • proposed initial release • resolution contract version 2**

This specification defines a local single-operator resolver. The [integration plan](integration-plan.md#version-2-request-and-response) contains a complete example. Curator has no installed runtime yet.

## Functional requirements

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

FR-09 and FR-14 cover only the bounded initial requirements above. Candidate extraction (FR-08), general knowledge promotion, FR-11 through FR-13, a general replay service and runtime analytics (FR-15) remain deferred.

## Input and output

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
| `recommended_answer` | Null except for a permitted, safe, current Worklog proposal under `CONFIRM_REQUIRED` or `AUTO_APPLY` |
| `evidence_refs`, `citations` | Array of unique reference strings and an object mapping each reference to a safe source locator. Use an empty array and object if no evidence can be shown |
| `requires_operator_confirmation` | False only for `AUTO_APPLY`. True for every other outcome, including blocks and errors |
| `delegation` | Required. Null except for `AUTO_APPLY`, which requires a safe object with nonempty `id`, positive integer `version` and nonempty `policy_revision` |

Version 2 introduces a result that can suppress a question. A version 1 caller must stay on the confirmation workflow. Reject unknown versions, mismatched identities, failed citation checks or inconsistent outcome, answer, delegation and confirmation fields. Never act solely on a false flag. Bind the response to the originating workspace, session and pending request. Never reuse a previous response.

## Source validation

- Require Worklog state v1 or v2. Absent version means v1. Validate `ticket_key`, `created_at` and `updated_at` against shared runtime rules. Missing optional fields do not establish eligibility.
- Match only an open item in `decisions`. Resolved items are historical. Exclude superseded items. Do not select by wording alone. Respect owners, blockers, `stops`, `waiting_on` and lifecycle.
- Match repository local directory and service catalog ID against ticket membership. Bind environment and workflow to verified host context. An explicit scope mismatch excludes that candidate. Never widen the query.
- Require trustworthy workspace and ticket association for every cited row. Preserve provenance and freshness metadata. Exclude unverifiable rows. Treat stale capsules, undetermined freshness and newer evidence as signals to investigate. A recent timestamp or score alone cannot establish support.
- Re-read live state before presenting evidence-based advice. Compare the snapshot described in [architecture](architecture.md#consistency-and-privacy). If it changes, discard the proposal and obsolete citations. A failed recheck is a dependency failure.

## Automatic eligibility

Automatic resolution is a **required initial capability**. The host defaults to `confirm` until the operator opts in to `auto` and Vault explicitly permits the class of choice in the active mode. This is separate from Vault’s session mode. A mandatory question, current operator instruction or force-confirmation setting wins over any grant. Curator may select only an explicit current Worklog proposal that already qualifies for confirmation.

The proposed authority is one operator-controlled, versioned register outside the repositories, read through the trusted host. No such upstream interface is assumed. The operator issues, supersedes and revokes grants through a governed process separate from ticket resolution. The register must expose authenticated reviewer identity, grant ID and version, active status, approval time, effective and expiry timestamps, current revision, supersession and revocation. A revoked version cannot be reactivated by replaying an older snapshot.

For the initial release require all of the following.

1. The host verifies an approved release, enabled policy revision, permitted Vault mode and a trusted allowlisted intent. Begin with informational report formatting. Never classify free text alone as delegated intent.
2. Exactly one current grant from the authorized operator covers the workspace, ticket, decision ID, intent, repository, service, environment, workflow, mode and exact proposed answer. Require exact values without wildcards. The grant may cover repeat requests for that precise choice. New tickets require a separate grant.
3. At trusted UTC time, approval has occurred and the effective time is inclusive, expiry exclusive. The current version is active, unrevoked and unsuperseded. Reject uncertain clocks, unknown fields, expired snapshots or ambiguous matches. Contradictory applicable grants are conflicts.
4. Worklog still has the same open, unblocked proposal. Fresh independent evidence supports it. A ranking score, resolved ticket, transcript or recorded confirmation alone cannot provide delegation.
5. The host revalidates the live decision, constraints, grant version, policy and session immediately before consuming the answer. Reject stale, duplicate or uncorrelated results. On a change, discard the answer and evaluate again under current facts or ask normally. Do not retry automatically with weaker policy.

A known lack of delegation, disabled automation, expired or revoked grant, ambiguous duplicate grant or forced confirmation leaves an otherwise eligible proposal at `CONFIRM_REQUIRED`. A failed required registry or policy read in auto mode yields `FALLBACK`. Do not contact the register for a confirmation-only session. A policy that forbids the underlying request yields `POLICY_BLOCK`. An auto restriction alone does not prohibit a permitted recommendation.

## Resolution order

Apply the first matching row. Stop unsafe reads immediately. Additional reasons come only from checks that could safely run. A block or failure never grants permission to continue an action.

| Priority | Condition | Outcome | Example primary reason |
|---|---|---|---|
| 1 | Authorization request, policy violation or attempted bypass of required clarification | `POLICY_BLOCK` | `AUTHORIZATION_REQUEST` |
| 2 | Invalid profile or input, failed sweep, missing ticket state, unsupported schema, timeout, malformed output or failed recheck | `FALLBACK` | `STATE_UNAVAILABLE` |
| 3 | Conflicting applicable evidence, duplicate matching IDs, mode disagreement or changed live snapshot | `CONFLICT` | `NEWER_CONTRADICTORY_EVIDENCE` |
| 4 | Unknown scope, stale or uncertain applicable evidence, sensitive choice, unresolved constraint on the proposal or mode that prohibits recommendations | `MANUAL_REQUIRED` | `STALE_CAPSULE` |
| 5 | No matching open decision or no usable evidence after filtering | `NO_MATCH` | `NO_ELIGIBLE_EVIDENCE` |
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
