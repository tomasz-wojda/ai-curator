# Runtime contracts and execution semantics

**v0.6 · documentation contract.** This profile completes the proposed [goal v1 envelope](specification.md#goal-contract). No parser, database or executable schema exists yet. Negotiate the runtime profile before dispatch. Unsupported clients retain their compatible decision workflow.

## Checkpoint v1

The runtime is the sole writer. Store one transactionally consistent snapshot with an append-only event and operation history. All identifiers are nonempty opaque strings. Revisions and counters are nonnegative integers, positive where specified. Timestamps are UTC. References must resolve in the bound workspace. Reject missing required fields, duplicate keys, unknown event kinds and unauthorized payloads before mutation.

| Required group | Fields and invariants |
|---|---|
| Identity | checkpoint_schema_version = 1, workspace_id, ticket_key, run_id, goal_id, goal_revision, checkpoint_version, lifecycle, created_at, updated_at. The first accepted event advances version 0 to 1 |
| Goal | Approved objective, requirement ledger, constraints, effective autonomy, permitted capabilities, policy revision, goal revision and active target revisions |
| Graph | Step map, criterion map, dependency and invalidation edges, branch holds, resource claims, current plan revision, outstanding verification requests |
| Authority | Owner ID, increasing fencing token, lease deadline, active session binding and grant references. Never retain credentials or treat a stored grant as current |
| Operations | Pending and completed operation IDs, attempts, provider references, status, receipts and reconciliation history |
| Limits | Original limits, consumed dispatch, lookup, verification, retry and replan counts, absolute deadline, next eligible wake and failed approach identities |
| Evidence | Proof references and revisions, source availability, affected criteria and invalidation reasons |
| Interaction | Pending issue IDs, escalation fingerprints, operator reply references and disposition, cancellation flag, terminal reason or null |
| Deduplication | Event ID to canonical input and accepted disposition, transition ID, checkpoint version and linked operation. Preserve across restarts for the run’s lifetime |

A proposed checkpoint_delta can name a pending step, graph update, hold, wake, proof reference or disposition. The host validates each typed change against the accepted graph. It derives counters, owner, timestamps, policy, budget and permissions itself. Reject arbitrary patches, changes to authority or goal revision, cycle creation and unexplained removal of dependencies. No partial acceptance.

## Event and result contracts

The goal envelope supplies run, event, revision and expected checkpoint. Each event additionally has kind, observed_at, trusted producer identity and payload. The host binds producer identity from the authenticated channel. Never trust a producer name supplied by an agent. Record receipt time separately.

| Kind | Required payload and effect |
|---|---|
| intake | Approved goal or draft reference and intake source revisions. Initialize once |
| step_result | Operation ID, attempt, step ID, target revision, outcome, effect certainty, observed time, provider receipt or explicit absence, evidence references, failure class or null |
| decision_result | Gap and step IDs, correlation ID, decision contract version and response. Respect the [decision contract](specification.md#decision-v3) |
| operator_reply | Pending issue ID, authenticated responder, answer or decline, effective scope and revision. Never promote implicitly |
| policy_changed, scope_changed | Changed source, old and new revisions and affected bindings. Revoke stale eligibility before scheduling |
| timer_due, external_observation | Wake or operation ID, due time or fresh source locator, observed result. Ignore superseded timers |
| pause, resume, cancel | Authenticated issuer, reason and expected revision. Resume requires fresh ownership and reconciliation |
| owner_changed, reconciliation_result | New fencing token or original operation ID, authoritative status, evidence locator and remaining uncertainty |
| verification_result | Criterion ID and [proof record](evidence-model.md#proof-invalidation). Reject self-attested completion |
| feedback | Link to a prior issue or decision, correction type and safe reference. No direct dispatch or approval |

For every event first authenticate the source and verify workspace and run identity. Return the recorded disposition for the same ID and identical input without executing it again. Reject reuse with different content. Compare checkpoint version and owner token inside the commit. A stale event cannot overwrite newer state. Reconcile a late external receipt under the current owner rather than losing evidence of an effect.

### Step and dependency records

A step has an ID, purpose, criterion IDs, prerequisites, capability ID, concrete target and revision, authority requirement, resource claims, expected observation, verifier ID, retry class, approach identity and state. States are pending, ready, dispatched, succeeded, failed, uncertain, held, invalidated or cancelled. A successful operation can still require an independent verification step.

Prerequisite edges require success, proof edges require current verifier acceptance, and resource exclusions prevent concurrent incompatible use. A held predecessor blocks descendants. Validate the directed prerequisite and proof graphs for cycles before scheduling. Break equal priorities by plan order then step ID. The host supplies trusted bindings for compact transition examples in the [integration plan](integration-plan.md#goal-example).

### Dispatch and fencing

1. Claim a workspace-scoped run lease with an increasing token. Proposed local defaults are a 30-second lease and a 10-second heartbeat. Clock uncertainty or missed renewal stops dispatch. Another owner must reconcile pending operations before resuming.
2. Validate the current goal, checkpoint, resources, budget, cancellation, capability and action-specific permission. Persist event acceptance, transition, pending operation, resource claim and budget reservation together before contacting an adapter.
3. Bind each effect to a logical operation ID stable across retries, with distinct attempt IDs. Record target, intended effect, input revision, capability, provider idempotency key if supported, authorization reference, receipt and timestamps. Recheck owner and authorization at the dispatch boundary.
4. Persist dispatch intent before the external call. A crash anywhere after intent leaves a possibly executed effect. Do not equate missing acknowledgement with non-execution. A local lease cannot fence an external provider on its own.
5. Commit result and independent verification in separate events. Only the current owner advances the checkpoint. Retain an old worker’s observed receipt for reconciliation without accepting its proposed transition.

## Operation lifecycle

PREPARED → AUTHORIZED → DISPATCHED → SUCCEEDED → VERIFIED. A known failure enters FAILED. A lost or ambiguous response enters UNKNOWN → RECONCILING. Only definitive evidence can move reconciliation to SUCCEEDED or FAILED. Otherwise escalate and retain the resource hold. FAILED may enter RETRY_PENDING and must pass AUTHORIZED again. Revocation before dispatch cancels the attempt. Cancellation after dispatch never implies reversal.

| Operation class | Retry and reconciliation | Compensation |
|---|---|---|
| Read or pure calculation | Retry transient failures within budget. Recheck target revision. Do not repeat deterministic failures unchanged | None |
| Isolated test or local build | Confirm sandbox and side effects first. Retry only after cleanup or changed inputs. Treat shared effects as writes | Discard owned disposable artifacts under existing authority |
| Repository edit | Compare expected base, actual diff and accepted target. Do not overwrite concurrent changes or blindly repeat patches | Separately approved selective change only |
| External effect with provider idempotency | Reuse the same provider key only within its documented validity and after current permission and result checks | Separate authorized provider operation |
| External effect without dependable identity | Require positive correlation or authoritative proof of non-execution. No blind resend. If inconclusive, stop the branch and escalate | Never assume rollback is possible |
| Irreversible, production or access change | Always use required external approvals. No automatic replay after ambiguous response | Operator-directed recovery |

**Example.** Jenkins accepts a build but the response is lost. Persist the original job, parameters reference, revision and any queue receipt. Reconcile by a trustworthy operation identity. A similar latest build is insufficient. If no unique match or proof of non-execution exists, keep the branch held. Independent read-only work may continue.

## Budgets

The v0.6 runtime profile adds max_lookups and max_verification_reads to the [goal budget](specification.md#goal-v1-input). Charge each call to exactly one primary pool. Agent actions consume dispatches, context reads consume lookups, and proof or final live reads consume verification capacity. Retries also consume a per-step retry allowance. Replans consume their own counter. Count failed attempts. Resume never replenishes a limit.

Before optional work reserve one final read per required live source plus any mandatory reconciliation capacity. Reject a plan that cannot reserve enough proof capacity. After the last dispatch, use only reserved reads and local evaluation before the deadline. Failure to obtain a required fresh observation prevents verification. Exhausted hard limits end the run. Safety reconciliation may continue outside the goal only under its separate governed process.

For retryable transient errors use delays of 1, 2, 4 seconds doubling to 30 seconds, honoring any longer provider wait. Never schedule beyond the deadline. Skip a repeated failed approach with unchanged target, plan, input and remedy. A policy-required return to PLAN always takes precedence over retry.
