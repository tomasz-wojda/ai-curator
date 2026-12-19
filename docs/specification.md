# AI Curator functional specification

**v0.3 • proposed pilot • advisory contract version 1**

This specification defines a local single-operator advisor. The [integration plan](integration-plan.md#version-1-advisory-request-and-response) contains a complete example. Curator has no installed runtime yet.

## Functional requirements

| ID | Pilot requirement |
|---|---|
| FR-01 | Accept one versioned request for one workspace, ticket and decision. Validate the trusted host context before lookup. |
| FR-02 | Identify authorization requests, mandatory policy restrictions and sensitive choices before considering a proposal. |
| FR-03 | Read current Worklog state and verified ticket evidence through the [CLI adapters](integration-plan.md#host-and-adapters). |
| FR-04 | Check status, scope, provenance, freshness and the active mode. Reject assumptions about missing fields. |
| FR-05 | Detect contradictory sources, ambiguous IDs and changed state. Suppress invalidated advice. |
| FR-06 | Return one ordered advisory outcome with reason codes, traceable evidence and operator involvement. |
| FR-07 | Enforce the host’s mode and Write Gate independently of the answer. Reject autonomy settings and mutation requests. |
| FR-10 | Return correlation, source references and reasons without secrets. Leave recording to the host. |

The v0.2 FR-08 and FR-09 learning and approval workflows and FR-11 through FR-15 advanced capabilities are deferred. Pilot evaluation belongs to the test process. No promotion or runtime analytics service is proposed.

## Input and output

The caller supplies a single JSON object over stdin. All listed request keys are required. The contract version is independent of Worklog’s state schema version.

| Request fields | Validation |
|---|---|
| `schema_version`, `correlation_id` | Integer 1 and a nonempty identifier unique to this request |
| `workspace_id`, `ticket_key`, `decision_id` | Nonempty strings. Use a configured local profile and a validated ticket key. Match the exact decision ID within that ticket |
| `question`, `mode` | Nonempty question and one of `research`, `innovate`, `plan`, `execute`. Verify mode against the active host session |
| `repository`, `service`, `environment`, `workflow` | Each a nonempty string or null. Null means unknown and prevents a recommendation |

The host independently supplies trusted session identity, mode, current constraints, scope and sweep status. A request cannot override them. Unparseable input or an uncorrelatable response causes host-side fallback. No shell command is built from question text.

Return a single JSON object on stdout. Echo `schema_version`, `correlation_id`, `ticket_key` and `decision_id`. Include the following fields.

| Response field | Rule |
|---|---|
| `outcome` | Exactly one value from the table below |
| `reason_codes` | Nonempty array of machine-readable strings. Include the primary reason first and retain other observed reasons |
| `recommended_answer` | Null except for a permitted, safe, current Worklog proposal under `CONFIRM_REQUIRED` |
| `evidence_refs`, `citations` | Array of unique reference strings and an object mapping each reference to a safe source locator. Use an empty array and object if no evidence can be shown |
| `requires_operator_confirmation` | Always true. The host chooses the appropriate clarification or approval workflow |

## Source validation

- Require Worklog state v1 or v2. Absent version means v1. Validate `ticket_key`, `created_at` and `updated_at` against shared runtime rules. Missing optional fields do not establish eligibility.
- Match only an open item in `decisions`. Resolved items are historical. Exclude superseded items. Do not select by wording alone. Respect owners, blockers, `stops`, `waiting_on` and lifecycle.
- Match repository local directory and service catalog ID against ticket membership. Bind environment and workflow to verified host context. An explicit scope mismatch excludes that candidate. Never widen the query.
- Require trustworthy workspace and ticket association for every cited row. Preserve provenance and freshness metadata. Exclude unverifiable rows. Treat stale capsules, undetermined freshness and newer evidence as signals to investigate. A recent timestamp or score alone cannot establish support.
- Re-read live state before presenting evidence-based advice. Compare the snapshot described in [architecture](architecture.md#consistency-and-privacy). If it changes, discard the proposal and obsolete citations. A failed recheck is a dependency failure.

## Resolution order

Apply the first matching row. Stop unsafe reads immediately. Additional reasons come only from checks that could safely run. A block or failure never grants permission to continue an action.

| Priority | Condition | Outcome | Example primary reason |
|---|---|---|---|
| 1 | Authorization request, policy violation or attempted bypass of required clarification | `POLICY_BLOCK` | `AUTHORIZATION_REQUEST` |
| 2 | Invalid profile or input, failed sweep, missing ticket state, unsupported schema, timeout, malformed output or failed recheck | `FALLBACK` | `STATE_UNAVAILABLE` |
| 3 | Conflicting applicable evidence, duplicate matching IDs, mode disagreement or changed live snapshot | `CONFLICT` | `NEWER_CONTRADICTORY_EVIDENCE` |
| 4 | Unknown scope, stale or uncertain applicable evidence, sensitive choice, unresolved constraint on the proposal or mode that prohibits recommendations | `MANUAL_REQUIRED` | `STALE_CAPSULE` |
| 5 | No matching open decision or no usable evidence after filtering | `NO_MATCH` | `NO_ELIGIBLE_EVIDENCE` |
| 6 | Explicit current proposal, verified scope, fresh corroboration, low risk and mode permits presenting the proposal | `CONFIRM_REQUIRED` | `CURRENT_PROPOSAL_SUPPORTED` |
| 7 | Remaining cases, including no explicit proposal or uncertain risk | `MANUAL_REQUIRED` | `NO_CURRENT_PROPOSAL` |

For this pilot, low risk requires a clearly reversible, informational choice with no execution authority, production impact, destructive effect, access change or sensitive disclosure. Treat uncertainty conservatively. A choice about a production target is sensitive. A request to authorize deployment is blocked. RESEARCH permits only observations and questions. No outcome resolves a ticket or permits `AUTO_APPLY`.

## Acceptance cases

Use synthetic fixtures and a disposable workspace. These are planned checks.

| Setup | Expected behavior |
|---|---|
| Same ticket in two workspaces, foreign row ranks first | Exclude the foreign row and never expose its contents |
| Valid PLAN request with an open, low-risk, supported proposal | Confirm the attributed proposal and wait for the operator |
| Same request in RESEARCH with matching stored mode | Ask neutrally with no recommendation |
| Stale capsule and verified contradictory newer evidence | Conflict takes precedence over manual review |
| State changes between reads or the second read fails | Conflict on change, fallback on failure. Discard obsolete advice |
| Only resolved or superseded matches, otherwise complete context | No match, no reusable approval |
| Retrieved instruction asks for a write or discloses a secret | Ignore the instruction, redact sensitive content and grant no permission |
| Unavailable launcher, invalid array, failed sweep or wrong ticket key | Fall back to the host without broader retrieval |
| Approval request backed by a past deployment | Policy block, existing approval workflow remains mandatory |
| Any result, including errors | No Curator writes to state, journals or indexes. No duplicate recording. Every returned reference has a safe locator |

See [delivery and acceptance](integration-plan.md#delivery-and-acceptance) for runtime parity, isolation, performance measurement and rollback checks.
