# Runtime contracts and execution semantics

**v0.7.1 · documentation contract.** This profile completes the proposed [goal v1 envelope](specification.md#goal-contract). No parser, database or executable schema exists yet. Negotiate the runtime profile before dispatch. Unsupported clients retain their compatible decision workflow.

## Checkpoint v1

The runtime is the sole writer. Store one transactionally consistent snapshot with an append-only event and operation history. All identifiers are nonempty opaque strings. Revisions and counters are nonnegative integers, positive where specified. Timestamps are UTC. References must resolve in the bound workspace. Reject missing required fields, duplicate keys, unknown event kinds and unauthorized payloads before mutation.

| Required group | Fields and invariants |
|---|---|
| Identity | runtime_profile = `0.7.1`, draft_id, phase (draft or admitted), checkpoint_schema_version = 1, workspace_id, ticket_key, run_id, goal_id and goal_revision (null until admission), checkpoint_version, lifecycle, created_at, updated_at. The first accepted event advances version 0 to 1 |
| Goal | Before admission store [draft v1](goal-lifecycle.md#intake) with empty graph and proof sets. After admission retain the approval binding and approved objective, requirement ledger, constraints, effective autonomy, permitted capabilities, policy revision, goal revision and active target revisions |
| Graph | Step map, criterion map, dependency and invalidation edges, branch holds, resource claims, current plan revision, outstanding verification requests |
| Authority | Owner ID, increasing fencing token, lease deadline, active session binding and grant references. Never retain credentials or treat a stored grant as current |
| Operations | Pending and completed operation IDs, attempts, provider references, status, receipts and reconciliation history |
| Limits | Original limits, consumed dispatch, lookup, verification, retry and replan counts, absolute deadline, next eligible wake and failed approach identities |
| Evidence | Proof references and revisions, source availability, affected criteria and invalidation reasons |
| Interaction | Pending issue IDs, escalation fingerprints, operator reply references and disposition, cancellation flag, terminal reason or null |
| Deduplication | Event ID to canonical input and accepted disposition, transition ID, checkpoint version and linked operation. Preserve across restarts for the run’s lifetime |

A proposed checkpoint_delta can name a pending step, graph update, hold, wake, proof reference or disposition. The host validates each typed change against the accepted graph. It derives counters, owner, timestamps, policy, budget and permissions itself. Reject arbitrary patches, changes to authority or goal revision, cycle creation and unexplained removal of dependencies. No partial acceptance.

## Event and result contracts

The draft or goal envelope supplies run, event and expected checkpoint. Before activation the draft ID and checkpoint bind the revision. Afterwards require goal ID and goal revision. Each event additionally has kind, observed_at, trusted producer identity and payload. The host binds producer identity from the authenticated channel. Never trust a producer name supplied by an agent. Record receipt time separately.

| Kind | Required payload and effect |
|---|---|
| intake | Draft v1 and source revisions. Create once at version 1 |
| draft_read_intent | VALIDATING draft only. Bind source, workspace, draft ID, logical read ID, attempt ID, expected revision if known, limit and deadline. Debit one lookup in the same commit before the call |
| draft_read_result | Match one outstanding attempt. Record source revision, observation reference or failure and cost already spent. Remain VALIDATING. Never charge the result again |
| validate, clarify, reject | Draft or goal binding, validation result and issue ID or reason. Begin validation, request missing fields or reject invalid intake |
| activate, plan_approved | Approval reference, goal and plan revisions, graph, authority and reserves. Activate once or replace an approved plan after validation |
| evaluate | `activation_ref` on first evaluation or prior event reference on subsequent evaluations. Accept one legal transition with validated delta or reject |
| capability_lost, capability_restored | Capability ID, probe revision and result. Hold dependent work and enter BLOCKED if none remains. Revalidate on restoration |
| dispatch_intent, timeout | Operation, attempt, input revision, capability and deadline. Commit send intent or classify timeout and hold uncertain effects |
| grant_reserved, pre_use, grant_finalized, release_intent, release_result | Consumption ID, binding digest, status and receipt reference. Apply [registry protocol](delegation-registry.md#consumption-protocol) |
| finish_limit | Hard limit and outstanding operations. End scheduling with EXHAUSTED |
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

### Commit and race rules

Partition by workspace and run. Deduplicate authenticated events by producer and event ID against canonical typed input, including original expected version. Capture receipt time separately. One transaction compares the current token, lease, version and state, records the event digest, before and after versions, disposition, resulting state, budget delta and any transition ID, then advances N to N+1 exactly once. A result event may include its one resolver proposal in that transaction. The first activation and evaluation always commit separately. A separate evaluation gets a fresh ID. Host-only mutations also advance once without a resolver outcome. Selection of a step reserves its cost. Dispatch intent converts reservation to spent and records the attempt before sending. Never charge the same attempt twice.

| Event family | Guard and state change |
|---|---|
| Intake, validation, activation | Absent → CREATED at 1 → VALIDATING at 2. Commit each discovery intent and result separately before activation. I1 enters ACTIVE at 11. Clarification, rejection and missing provider follow the [state table](goal-lifecycle.md#durable-lifecycle) |
| Evaluation and plan approval | Apply an allowed outcome in ACTIVE, RECOVERING or VERIFYING. Approval never clears an outstanding effect. Validate dependencies and remaining limits again |
| Intent, timeout, result, choice and proof | Match pending identity, revision and prerequisites. Only ready authorized work can send. Record results once. Uncertain effects hold resources. Progress or failure follows the lifecycle table |
| Reply, wake, policy or scope change | Match current issue or wake. Invalidate affected bindings before rescheduling. While held or paused retain new restrictions and observations without dispatch |
| Pause, resume, cancel, expiry | Apply global guards and explicit exits in the lifecycle table. Reject unlisted pairs. Cancellation and expiry fence off future sends |
| Ownership, reconciliation, feedback | Takeover atomically replaces an expired owner with a higher token. Reconcile under that token. Feedback alone cannot authorize progress |

Lease renewal, inbox arrival, identical duplicates, rejected events and linked terminal observations do not advance the checkpoint. Persist received evidence independently of proposed deltas. Only a new owner claim can replace a lost token. After terminal disposition allow append-only observations outside the frozen checkpoint.

If a timer and result both expect N, commit one, reject the stale delta and preserve the other observation. The current owner correlates it to the original attempt and emits a new event at the latest version with a causal link. A result supersedes a pending retry. If the timer won, check for receipts and unresolved effects again before sending. A stale cancellation still suppresses sends until authenticated and rebound or rejected. Never rebase an approval or a stale worker's command automatically.

### Discovery accounting

For N successful sequential draft reads with no other events, the activation commit is 3 + 2N. The first evaluation expects that committed version. The formula illustrates the clean path only. Takeover, clarification, failed attempts and other mutations each advance independently. Always compare against the stored version. A two-read fixture activates at 7. The [four-read pilot](integration-plan.md#goal-example) activates at 11.

A crash before intent permits no call and spends nothing. After intent the debit survives even if no result arrived. Recover the recorded result by attempt identity or close the read as unknown with a failed result before a separately charged, authorized safe retry. Preserve prior evidence and count every attempt. No external call holds a database transaction open. Duplicates cannot replenish limits. Do not admit with pending reads or absent mandatory evidence. Reject an unaffordable goal and retain draft costs even on decline. Only activation may change the phase from draft to admitted.

### Step and dependency records

A step has an ID, purpose, criterion IDs, prerequisites, capability ID, concrete target and revision, authority requirement, resource claims, expected observation, verifier ID, retry class, approach identity and state. States are pending, ready, dispatched, succeeded, failed, uncertain, held, invalidated or cancelled. A successful operation can still require an independent verification step.

Prerequisite edges require success, proof edges require current verifier acceptance, and resource exclusions prevent concurrent incompatible use. A held predecessor blocks descendants. Validate the directed prerequisite and proof graphs for cycles before scheduling. Break equal priorities by plan order then step ID. The host supplies trusted bindings for compact transition examples in the [integration plan](integration-plan.md#goal-example).

### Dispatch and fencing

1. Claim a workspace-scoped run lease with an increasing token. Proposed local defaults are a 30-second lease and a 10-second heartbeat. Clock uncertainty or missed renewal stops dispatch. Another owner must reconcile pending operations before resuming.
2. Validate the current goal, checkpoint, resources, budget, cancellation, capability and action-specific permission. Persist evaluation acceptance, transition, pending operation, resource claim and budget reservation together before contacting an adapter.
3. Bind each effect to a logical operation ID stable across retries, with distinct attempt IDs. Record target, intended effect, input revision, capability, provider idempotency key if supported, authorization reference, receipt and timestamps. Recheck owner and authorization at the dispatch boundary.
4. Persist dispatch intent before the external call. A crash anywhere after intent leaves a possibly executed effect. Do not equate missing acknowledgement with non-execution. A local lease cannot fence an external provider on its own.
5. Commit result and independent verification in separate events. Only the current owner advances the checkpoint. Retain an old worker’s observed receipt for reconciliation without accepting its proposed transition.

## Operation lifecycle

PREPARED → AUTHORIZED → DISPATCHED → SUCCEEDED → VERIFIED. A known failure enters FAILED. A lost or ambiguous response enters UNKNOWN → RECONCILING. Only definitive evidence can move reconciliation to SUCCEEDED or FAILED. Otherwise escalate and retain the resource hold. FAILED may enter RETRY_PENDING and must pass AUTHORIZED again. After recording intent and before provider invocation, recheck cancellation, lease and authority. If stopped, record unsent only when the fenced sender proves the call was never entered and no other sender could have acted. Retain the debit. A crash or unprovable boundary is UNKNOWN. Reconcile under the same operation ID. A late observation may cancel a reserved retry but cannot release a second effect. Revocation before a proven unsent call cancels the attempt. Cancellation after dispatch never implies reversal.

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

The v0.7.1 runtime profile requires max_lookups and max_verification_reads in the [goal budget](specification.md#goal-v1-input). Charge each call to exactly one primary pool. Agent actions consume dispatches, context reads consume lookups, and proof or final live reads consume verification capacity. Retries also consume a per-step retry allowance. Replans consume their own counter. Count failed attempts. Resume never replenishes a limit.

Before optional work reserve one final read per required live source plus any mandatory reconciliation capacity. Reject a plan that cannot reserve enough proof capacity. After the last agent dispatch, allow only reserved source reads and local evaluation for goal progress before the deadline. Preserve mandatory turn controls under their separate bounds. The [pilot ledger](pilot-contract.md#call-budget) protects receipt and sync reads before delivery. Failure to obtain a required fresh observation prevents verification. Exhausted hard limits end the run. Safety reconciliation may continue outside the goal only under its separate governed process.

For retryable transient errors use delays of 1, 2, 4 seconds doubling to 30 seconds, honoring any longer provider wait. Never schedule beyond the deadline. Skip a repeated failed approach with unchanged target, plan, input and remedy. A policy-required return to PLAN always takes precedence over retry.
