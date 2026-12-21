# AI Curator v0.7.1 Phase 0 acceptance reassessment

**Recommendation — accept the four revised design criteria and proceed to Phase 1 contract capture after operator and maintainer review.** Fixture discovery can start immediately. No further architecture revision is needed to begin that work. Keep live automatic selection, unattended delivery and upstream mutation disabled.

The [implementation plan](implementation-plan.md#phase-0--architecture-and-contract-stabilization) explicitly accepts test designs at Phase 0. This report supplies an independent technical assessment for task 0.19. Formal acceptance requires the operator and maintainers to review the decisions, owners, negative cases and blocked paths. Their sign-off and live execution evidence are still outstanding. No checklist items have been marked complete.

## Baseline and evidence

| Repository | Revision | Material checked |
|---|---|---|
| ai-curator | `6bd05c5` | Current v0.7.1 contracts, examples, plan, acceptance corrections, drift and historical review |
| ai-vault | `8ba9b3e` | Mode and write rules, Cursor sync hook, journal contract and writer |
| ai-worklog-framework | `dfdf040` | Shared journal contract, state loading in both runtimes and Groovy Jira ticket reader |
| ai-memory-ingester | `ab42a57` | Journal identity, deduplication, record-event exit behavior and ticket query access |

All checkouts were clean at the start. Static checks covered the 24 baseline Markdown files, 314 local links in the checked sections, seven JSON examples, paired identifiers, decision flags, citation keys, table structure and numbering. The plan contains 82 tasks, 40 acceptance rows and 57 regression cases. All 13 provider probe rows are present. The I1 JSON budget and activation references agree with the arithmetic below. No adapter was executed and no live state was accessed. The traces below are expected outcomes from contract walkthroughs.

## Decision record

| Gate | [v0.7 result](phase-0-acceptance-v0.7.md) | v0.7.1 technical assessment | Evidence and remaining condition |
|---|---|---|---|
| P02 | Fail | **Pass for design** | Each durable fact has a writer and recovery rule. The current writer chain still needs a two-response replay demonstration |
| P05 | Fail | **Pass for design** | Draft charges, restoration, terminal priority and fencing now give deterministic outcomes for the reviewed races. Test crash boundaries before durable rollout |
| P07 | Blocked | **Pass for design** | The declared fixture funds mandatory observations, independent delivery and reconciliation. Actual provider call counts must be measured before admission |
| P08 | Blocked | **Pass for design** | K12 and K13 now identify missing readers, accountable roles and blocking evidence. Availability and compatibility remain unverified |

The previous P01, P03, P04 and P06 design passes still hold for the affected paths. The combined recommendation is eight design passes, comprising four reassessed and four carried forward. This is not a claim that eight live tests ran.

## P02 — Ownership and recovery

The [writer matrix](runtime-architecture.md#state-ownership), [grant protocol](delegation-registry.md#consumption-protocol) and [response recovery rules](pilot-contract.md#turn-identity-and-recovery) now separate four facts that could previously be confused.

| Fact | Authority | Failure trace and expected result |
|---|---|---|
| Intent, debit, attempt and release | Fenced runtime | Preserve charges and holds on takeover. Reconcile under the same attempt. An exhausted status allowance stays exhausted |
| Consumption | Registry service | Revocation before finalization rejects pending use. After finalization retain the record and independently gate release. Missing status evidence quarantines the choice |
| Report delivered to the intended destination | Delivery provider observed through K10 | Missing acknowledgement permits bounded reconciliation. No journal entry, draft or consumed grant substitutes for readback |
| Response identity, audit and stored observation | Vault writer owns response mapping and audit reconciliation. Ingester owns the journal observation | Two replies under one assignment have distinct stable identities. Identical replay returns the same disposition. Changed content under a reused ID fails |

Worklog remains the ticket-state writer. Jira remains authoritative for board state. The independent recovery journal protects continuity across restore. No local record authorizes reconstruction of an external result by resending it.

**Live blocker — S19.** Vault `skills/worklog-chat-memory/references/journal-writer-contract.json` and Worklog `shared/journal-writer-contract.json` expose the existing prompt-oriented contract. Ingester `lib/JournalEvent.groovy:117–139` uses source and prompt for idempotency when available and prompt ID for logical grouping. `lib/JournalStore.groovy:53–69` can return a stored observation. `08_record_event.groovy:106–110` can then exit successfully. Vault `skills/worklog-chat-memory/scripts/record_turn.py:200–229` appends the audit entry on success. A zero exit cannot prove the second response was independently stored.

Capture assignment A, report R, notice N, both retries, conflicting content and crashes before and after the audit append. Verify two distinct logical observations, two matching audit entries and no duplicate send. If the producer cannot supply stable per-response identity or the writer cannot reconcile keyed appends, require the [coordinated upstream changes](upstream-changes.md#response-identity-and-interrupted-writes) before live use.

## P05 — Lifecycle and crash boundaries

The [phase guards](goal-lifecycle.md#durable-lifecycle) and [discovery accounting](execution-semantics.md#discovery-accounting) resolve the earlier version conflict. The clean activation version is 3 + 2N for N sequential reads. Extra accepted mutations advance separately.

| Paper trace | Expected state and accounting |
|---|---|
| I1 and S13 | Create at 1, validate at 2, four intent/result pairs at 3–10, activate at 11. Event 12 expects 11, transition commits at 12 and first agent intent at 13 |
| Two-read control and I2 | Two reads activate at 7 only on a clean admitted path. An incomplete draft holds the issue, returns to validation on a bound answer or ends REJECTED on decline |
| Crash before or after a draft intent | Before commit no call or debit. After commit preserve one spent lookup. Recover the result or close the attempt as unknown before a separately charged safe retry |
| Paused wait or verification | Authenticate and revalidate. Restore the original wake or earliest unfinished check. Unknown effects take priority. A BLOCKED draft cannot enter admitted recovery |
| Cancellation across intent | Suppress provably unsent work and retain the debit. Treat uncertain execution as UNKNOWN. Late receipts cannot rewrite terminal state |
| Timer, result and owner races | Reject stale deltas while preserving the original observation. The current owner correlates once. A stale worker cannot stop a successor or release an uncertain effect |

Retain S09, S13–S16, T08–T10 and Q6. Add a fixture variant for pause after selection but before intent. Confirm the original reservation is either retained once or released before reselection. Never convert an unsent reservation into two charges. This is a fixture detail to settle before the scheduler implementation.

## P07 — Verification and capacity

The [worked goal](integration-plan.md#goal-example), [call budget](pilot-contract.md#call-budget) and [proof requirements](evidence-model.md#delivery-and-final-verification) agree for a provider that satisfies the stated one-observation assumptions.

| Pool | Arithmetic for the timeout path | Boundary |
|---|---|---|
| Dispatch | 2 log attempts + Git revision + preparation + delivery = 5 | No ordinary agent dispatch remains after delivery |
| Lookup | 4 intake + 5 choice + 1 post-sync + 1 bounded refresh = 11 | Seven remain at activation. Protect the post-sync lookup before sending |
| Verification | 3 initial + 11 final + 1 reconciliation = 15 | After initial log and Git checks, protect the remaining 13, including the first delivery readback |
| Post-completion | One separately authorized notice, readback and sync under a finite deadline | Notice failure fails the trial and leaves the completed report receipt immutable |

Final proof covers log, Git revision, delivery receipt, Worklog state, service scope, Jira issue, repository guidance, template, effective policy, grant status and coverage. A changed build invalidates C1 and dependent C2. Grant or template drift reopens affected report evidence. A Jira acceptance change requires goal review. Reject completion if the final observations cannot be tied to the same valid authority boundary. The last reconciliation slot is never discretionary.

**New adapter constraint — K12.** Worklog `groovy/src/main/groovy/ai/worklog/framework/adapters/JiraOperatorAdapter.groovy:39–70,329–415,473–498` reads the issue, then fetches worklogs, comments and assignment data. Some reads paginate. The normalized issue includes description and updated time. This does not establish a complete, revision-bound acceptance field for the target Jira configuration.

Do not cost this full ticket command as a single issue-only observation. With one request for each of the four resources, using that route at intake and final verification adds three calls to each pool. Preserving all existing reserves would require at least 14 lookups and 18 verification calls in that example, before pagination. Extra data also needs permission. Retain the 5/11/15 fixture for a bounded issue-only K12 reader. Otherwise measure the actual path, approve its scope and reprice the trace before admission. Recompute the activation version for extra draft reads. This is a provider selection constraint, not a defect in the synthetic arithmetic.

## P08 — Capability gates against upstream

| Binding and accountable role | Remaining evidence | Blocked path |
|---|---|---|
| K1–K5, deployment, runtime, registry and Vault owners | Prove recurring write authority, distinct identities, clock and recovery continuity, authenticated controls and independent disable. Vault `skills/CROSS_SKILL_INTEGRATION.md:74–82,129` retains mode and write restrictions | Persistent live scheduling and automatic use |
| K6, Worklog maintainer | Groovy `core/StateManager.groovy:14–31` can synthesize state. Python `python/src/ai_worklog_framework/state/manager.py:36,114–122` can default after invalid or empty input. Capture strict original-source evidence and post-sync revisions under S17 | Decisions relying on unverified ticket state |
| K7, Ingester maintainer | `03_query_memory.groovy:19` and `lib/TicketRetrieval.groovy:199–204` retain initialization and missing-file risks. S18 requires non-creating access and health tied to the query. Repeat freshness and collision controls | Required history retrieval. I1 may omit history only under its approved source manifest |
| K8–K11, agent, build, bridge and verifier owners | Verify independent log and source checks, send and readback, writer recovery and transitive proof. Vault `harness/cursor/hooks/require-ticket-sync.py:43` can request another response. Exercise the real stop hook and count extra turns | Unattended report and no-prompt claim |
| K12, Jira integration owner | Demonstrate an authorized issue projection, explicit acceptance mapping, current status, revision and bounded request count. Reject stale or denied reads | Live intake and final acceptance |
| K13, policy owner | Demonstrate a complete revision-bound coverage record or ordered invalidations through use. Inject a missing update, expired watermark and contrary instruction beyond the ranked window | Recommendations requiring that coverage and proof-dependent completion |

K13 is the largest unresolved live capability. A collection of successful reads cannot by itself prove a common validity boundary. The design now specifies the required guarantee and denies use on gaps. No deployed cross-source guarantee was established in this review.

## Other affected gates

- **P01 and P03.** K12 and K13 have owners. The [origin rules](specification.md#candidate-validation-by-origin) accept a supported intermediate answer with a null decision ID and preserve strict ticket identity. Incomplete coverage requires manual handling without a proposed answer. Failed mandatory access yields fallback.
- **P04.** Keep Q1–Q6. Replay a changed payload under a reused response ID and a crash after the status allowance was spent. Never spend a second allowance on takeover.
- **P06.** The [governed response sequence](pilot-contract.md#governed-response-sequence) blocks an unsupported PLAN path. Require approval for recurring writes, response ordering and independent notice delivery. The choice of Cursor grants none of these permissions.

## Handoff decision

1. **Now** — begin disposable Phase 1 discovery. Keep the four-read I1 trace as the reference. Capture the full Jira reader separately. Record a K13 negative control and a two-response journal collision control.
2. **Before formal Phase 0 closure** — record the operator and maintainer decision for task 0.19, the accepted owners and the disabled paths. A missing decision remains pending.
3. **Before Phase 2 implementation** — satisfy A1–A6 with versioned synthetic inputs, expected events, per-call costs, negative cases and sanitized evidence. Resolve the pre-intent reservation variant. Do not waive missing required captures.
4. **Before live operation** — pass the applicable provider probes, writer recovery, independent delivery, policy and rollback gates. A failed provider blocks dependent work. Do not broaden source access to rescue the demonstration.

No new specification version is recommended on the evidence reviewed. Reopen an affected design gate if fixture discovery disproves one of its assumptions.
