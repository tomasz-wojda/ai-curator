# Final Phase 0 acceptance review of AI Curator v0.7

**Decision — keep Phase 0 open for targeted contract corrections.** Start disposable fixture discovery now. Do not freeze the resolver schema, checkpoint implementation, automatic release or live reporting path yet. The architecture can stay. The outstanding work is to agree on specific traces and the evidence they require.

## Review basis

| Repository | Reviewed baseline | Scope |
|---|---|---|
| ai-curator | `44f17ca` | 19 modified files, new `pilot-contract.md` and three preserved historical documents |
| ai-vault | `8ba9b3e` | Developer protocol, cross-skill rules, Cursor harness, chat-memory writer |
| ai-worklog-framework | `dfdf040` | Session and journal contracts, Groovy and Python state paths, reconciliation |
| ai-memory-ingester | `ab42a57` | Query and retrieval paths, journal identity, storage and record-event response |

The working tree reviewed at the start was committed as `44f17ca` during the review. The same 23-file fingerprint was verified after the commit. The SHA-256 of the reviewed Markdown set is `02d9348335e609eb1edb11722d883de236ec4bfcfbc5a42e1b8e81959a16d32c`. Combine the 23 baseline files in ascending repository-relative path order, each as UTF-8 forward-slash path, NUL, UTF-8 text normalized to LF, NUL. Exclude this review.

The review covers both READMEs, AGENTS, specification, design, architecture, runtime architecture, goal lifecycle, execution semantics, delegation registry, evidence model, capability catalog, operations, pilot contract, integration plan, upstream changes, implementation plan, gap register, memory assessment and current drift. The [vision](ai-curator.md), [v0.5 assessment](assessment_gaps_v0.5.md), [v0.6 review](phase-0-review.md) and prior drift entries provide historical context.

Static checks passed for 259 local Markdown links in the checked sections, seven JSON examples, paired identifiers, delegation flags, citation keys, sequential checklist and case numbering, table widths, fence balance and Git diff whitespace. The plan has 76 tasks, 40 acceptance rows and 57 regression cases. JSON parsing does not prove semantic validity. No runtime, adapter, credential, service, network or live ticket trial was performed. No operator or maintainer sign-off is inferred.

## Acceptance decision

The [Phase 0 criteria](implementation-plan.md#phase-0--architecture-and-contract-stabilization) assess the design. A design pass does not certify deployment. Fail means conflicting or missing contract behavior. Blocked means a required binding or proof remains unresolved. **Four pass, two fail and two are blocked.**

| Gate | Result | Reason and closing evidence |
|---|---|---|
| P01 | Pass | K1–K11 assign runtime roles, locations, trust boundaries and failure behavior. Keep the supervisor, operator control, registry and Cursor identities separate |
| P02 | Fail | Grant ownership is clearer. The two-response journal has no agreed identity and partial-write reconciliation rule across the writer and Ingester. Close V4 with a replay trace |
| P03 | Pass | Authority for facts, discretion, preference, confirmation and effects is defined. V1 still prevents a deterministic wire implementation |
| P04 | Pass | The six operation classes have negative controls Q1–Q6. Preserve denial tests for excluded operations. Apply V2 to intake reads as well |
| P05 | Fail | The clean admission and interrupted-state paths are not fully expressible under the commit rules. Close V2 and V3 with a single legal trace per case |
| P06 | Pass | The proposed PLAN matrix explicitly blocks missing permissions. The live pilot is currently blocked under V5. No new Vault exception is assumed |
| P07 | Blocked | Transitive invalidation and reserves are sound requirements. The I1 ledger has no demonstrated binding for all required intake and final authority observations. Close V6 |
| P08 | Blocked | K1–K11 improve ownership. The mandatory Jira intake and independent source coverage paths lack complete provider and fixture bindings. Close V6 |

## Before implementing the affected contracts

### V1 — Two resolver outcomes are ambiguous

**Resolver owner · F1, F3, F8 · R06–R09, S03–S04, T04.** See [v3 overrides](specification.md#decision-v3), [response fields](specification.md#input-and-output), [ordered rules](specification.md#resolution-order), [source integrity](pilot-contract.md#source-integrity) and [evidence rules](evidence-model.md#mandatory-retrieval-safeguards).

| Counterexample | Conflict | Recommended acceptance result |
|---|---|---|
| Valid intermediate service-order gap, null decision ID, exact rule and independently verified template | The v3 paragraph substitutes a supported candidate in rows 5–7. The inherited recommended_answer field still requires a current Worklog proposal. The worked q-51 answer has none | Explicitly extend the response field and eligibility predicates for intermediate v3 only. Accept the rule-derived answer when all gates pass. Keep v2 and ticket origin strict |
| Healthy authorized subset, independently supported proposal, incomplete authoritative conflict coverage | Pilot text allows confirmation where permitted. Priority 4 and evidence precedence require manual handling | Require MANUAL_REQUIRED, null answer and null delegation. Permit confirmation only after full required coverage is established |
| Mandatory source unavailable versus a verified empty source | Priority 2 outranks filtering and priority 5 | FALLBACK for required outage. NO_MATCH only when healthy absence survives earlier rules |

Freeze expected output fields and reason codes for each case. Include an intermediate rule in confirmation-only mode with permitted guidance access but no grant inspection. Do not manufacture a Worklog decision to satisfy a shared validator.

### V2 — Intake cannot yet account for every durable read

**Runtime owner · F1–F2 · I1, I2, S13–S14.** Compare [draft intake](goal-lifecycle.md#intake), [commit rules](execution-semantics.md#commit-and-race-rules) and the [worked example](integration-plan.md#goal-example).

The clean path promises CREATED at 1, VALIDATING at 2, ACTIVE at 3 and the first evaluation expecting 3. Two discovery calls are already spent. The same contract advances every state mutation, charges attempts before sending and separately commits results. There is no draft read event or explicit way to recover those charges if the host dies between the calls. Treating them as ordinary dispatches changes the example's expected version.

Pick one rule. Prefer a versioned draft read intent and result under the same owner fence. For two sequential successful reads with one commit per intent and result, the proposed trace becomes create 1, validate 2, first intent/result 3–4, second intent/result 5–6, activate 7, evaluate against 7. Alternatively retain version 3 only with an explicitly separate durable admission ledger and atomic handover. Never hold a SQLite transaction open across a provider call.

Acceptance requires crash before and after each read, a declined draft, restart after the first spend, and failed admission with no grant or agent effect. The activation record must retain every debit and the original deadline. Update S13 and the JSON pair together.

### V3 — Separate durable observations from authority to act

**Runtime and registry owners · F2–F3 · S09, S14–S16, T08–T10.** The [lifecycle](goal-lifecycle.md#durable-lifecycle) preserves interrupted obligations. The [event model](execution-semantics.md#event-and-result-contracts) still leaves several competing paths.

| State and stimulus | Missing decision | Required assertion |
|---|---|---|
| PAUSED after waiting for a receipt, then resume | VALIDATING can return ACTIVE or RECOVERING but cannot directly restore WAITING_EXTERNAL or VERIFYING | Define restoration through guarded transitions. A hold survives resume and no new work races a missing receipt |
| BLOCKED before activation, then reconciliation | BLOCKED permits RECOVERING while the checkpoint can still be a draft | Forbid active recovery or evaluation without an admitted goal. Return a draft to validation |
| Policy change or cancellation after dispatch intent, before provider call | The operation model distinguishes preparation and dispatch, but the crash rule treats intent as possibly executed | Distinguish demonstrably unsent from unknown. Stop a known unsent call. Reconcile any uncertain intent and preserve its charge |
| Finalize succeeds, acknowledgement lost, owner changes | Registry consumption status survives. Local release authority must still be fresh | New owner queries the same ID, checks policy, goal and fence, never resends an uncertain release. No conversion of a historical receipt into authority |
| Same attempt returns after a timer or terminal cancellation | A stale delta must be rejected while its observation survives | Persist one correlated observation, invalidate retry eligibility and never rewrite the terminal checkpoint |

The last two rows are strong existing safeguards to retain as controls. Add the missing state and phase guards to the transition table. Specify how a lost result is recovered when a new owner has already consumed the one permitted status lookup. The safe default is quarantine.

## Before the live pilot

### V4 — Two Cursor responses can collapse into one journal observation

**Vault writer and Ingester owners · F6 · K2, K10, S19.** This is a conditional collision found by source inspection. It has not been reproduced live.

1. The [pilot](pilot-contract.md#plan-and-turn-policy) asks for a delivered report and a separate completion notice under one operator assignment. Vault `harness/cursor/rules/worklog-chat-memory.mdc:10–11` requires recording each response. Worklog `shared/journal-writer-contract.json:7–27` requires source identity, user text and assistant text. Prompt ID is optional.
2. Ingester `lib/JournalEvent.groovy:117–139` uses source identity plus prompt ID for idempotency when present. Its logical turn key also uses the prompt ID. If both responses reuse that pair, different assistant text does not distinguish them.
3. `lib/JournalStore.groovy:53–69` returns the existing observation and stored hash on a key hit. `08_record_event.groovy:106–110` prints the result and exits successfully. Vault `skills/worklog-chat-memory/scripts/record_turn.py:200–229` appends the audit entry on success without comparing the returned event identity to the second response.
4. The possible result is two prompt.log entries and only one authoritative observation. A crash after journal commit but before the audit append creates a separate recovery problem. Omitting prompt ID can instead produce unstable retry identity.

**Acceptance.** Agree a producer-supported identity per actual response, stable on retries, with a separate link to the original assignment. Keep exact user text and genuine Cursor provenance. Never invent a second user prompt. Capture two different replies, a replay of each, changed content under a reused ID and failure between journal and audit writes. Require two distinct verified observations, exactly one corresponding audit entry each and visible failure for conflicting content. Verify correlation after ingestion, including logical grouping. Block the second turn if the writer cannot prove the binding. Keep reconciliation with the existing writer.

### V5 — A supported producer name does not authorize an unattended trial

**Vault and bridge owners · F5–F6 · K1–K5, K10, S11, S16, S19.** Worklog `schemas/ticket-state.schema.json:192–197` permits Cursor and Claude. That resolves the proposed IDE name only.

- Vault `skills/CROSS_SKILL_INTEGRATION.md:74–82` requires explicit mode, immediate PLAN on deviation and the Write Gate. A provisioned directory does not cover subsequent checkpoint, grant or recovery writes. Identify the governed process and exact policy for recurring persistence, or keep K1 disabled. No exception follows from a goal assignment.
- `skills/developer-protocol/SKILL.md:28–41,59–61` requires a PLAN checklist and limits discretion. R-29 at `skills/CROSS_SKILL_INTEGRATION.md:129` requires the ticket sync line at the end of applicable responses. Agree an ordered response fixture with mode declaration, checklist and required sync footer. Test the actual Cursor stop hook at `harness/cursor/hooks/require-ticket-sync.py:43`. It can request a follow-up when synchronization is missing. Count any extra turns and reconcile before completion.
- Demonstrate a supported way to emit and independently observe a second response without a new operator prompt, bind K3 replies to the pending issue and keep emergency disable available when Cursor disconnects. Capturing generated text alone cannot establish delivery. If unavailable, keep C2 open or seek approval for a different pilot objective.

### V6 — The pilot budget balances only under unstated source assumptions

**Pilot and verifier owners · F4, F7–F8 · K6–K11, S06–S07, S17–S19.** The [call budget](pilot-contract.md#call-budget) adds up correctly for the calls listed. The issue is coverage.

| Pool | Stated allocation | Missing evidence |
|---|---|---|
| Dispatch | 5 of 5 on the retry path | No spare dispatch. Confirm failed log read, retry, Git check, preparation and delivery exhaust this pool. Completion notice requires its own authority |
| Lookup | 7 planned plus 1 bounded refresh | Intake separately names current Jira description and acceptance, Worklog, repository guidance, ownership and relevant history. Only state and service scope are explicitly funded at intake |
| Verification | 3 initial, 4 final and 1 reconciliation | Final log, revision, receipt and ticket state do not by themselves establish current formatting authority, template revision or absence of supersession |
| Control | Finite probes and registry calls | Name the authenticated change feed or recheck for each cached binding. A new source observation consumes a pool even during control traffic |

Define the required source manifest for I1, including approved omissions and their rationale. Identify who supplies current Jira acceptance and how it is revision-bound. A synthetic frozen ticket is suitable for the offline case. K6 ticket state alone cannot establish current Jira requirements. If template, policy and grant remain valid through a trusted observation, state its freshness and invalidation guarantees. Otherwise cost the extra reads before admission.

Replay with the last dispatch spent, a revoked rule after report preparation, a changed template, an R-29 update, an unavailable Jira source and a lost delivery acknowledgement. Require invalidation or a blocked run whenever current proof cannot be established. Never consume the reconciliation slot as discretionary capacity.

## Upstream controls already specified correctly

These are open integration gates. The current design already requires safe failure. Keep the existing contracts unless fixture evidence calls for a change.

| Dependency | Source evidence at the pinned revision | Required capture |
|---|---|---|
| Worklog Python | `python/src/ai_worklog_framework/state/commands.py:53–58` renders loaded state. `state/manager.py:36,114–122` substitutes defaults on falsy data or after decode or I/O failure | S17 must include an empty object, invalid JSON, array and unreadable file in addition to genuine empty decisions. Require strict producer provenance |
| Worklog Groovy | Under `groovy/src/main/groovy/ai/worklog/framework/`, `core/StateManager.groovy:14–31` can synthesize state on a non-map. `commands/ReconciliationCommands.groovy:72–79` renders before choosing system error, blocked or success | Compare both runtimes, classify JSON plus exit code and retest after R-29. A valid-looking default cannot authorize a recommendation |
| Ingester read safety | `03_query_memory.groovy:19`, `lib/Config.groovy:400–404` and `lib/TicketRetrieval.groovy:199–204` retain directory creation, empty-on-missing and ordinary SQLite open paths | S18 must verify read-only behavior including side files, partial availability and removal between probe and query. Keep K7 disabled without query-bound health |
| Ingester evidence | `lib/TicketRetrieval.groovy:61` emits `authoritative`. `lib/MemoryRetrieval.groovy:292,550–553` groups that label but the stale branch tests `authority` | Repeat S01–S03 against the deployed JAR. Verify a fresh child under a stale parent, facet collisions, independent roots and contrary evidence outside the top 20 |

## Closing the review

| Original review and checklist coverage | Disposition |
|---|---|
| F1–F2 · 0.3–0.5, 0.16 | Draft separation and fencing are useful. Settle V2–V3 before store or scheduler implementation |
| F3 · 0.6–0.7 | Finalization is now an explicit consumption point. Keep recovery, revocation and override controls. Settle V1 before producing the candidate |
| F4 · 0.11, 0.13–0.14 | Retain K10 readback and transitive invalidation. Close V6 before claiming the worked example is affordable |
| F5–F6 · 0.1–0.2, 0.8, 0.17 | Ownership and default denial are clear. Resolve V4 and V5 before live use |
| F7–F8 · 0.9, 0.12 | Strict state and non-creating query requirements stand. Capture both Worklog runtimes and the actual Ingester build |
| F9 · 0.10, 0.15, 0.18 | Q1–Q6 cover the effect classes. Trial entry and release evidence are now separate. Retain the S20 negative control |

**Recommended sequence**

1. Start the Phase 1 discovery work expressly allowed during Phase 0. Use disposable fixtures, source inventories and labelled expected traces. Keep live automatic use disabled.
2. Agree the V1 response matrix, V2 budget and version trace, V3 state guards, V4 response identity and V6 provider manifest. Update the affected specifications, examples and case expectations together. The existing suites can accommodate these controls.
3. Reassess P02, P05, P07 and P08 with the operator and maintainers. Record approval or a specific blocked disposition. Recheck any affected passing gate. Design acceptance requires a testable provider contract and safe disabled behavior. Actual deployed success belongs to the later phases.
4. Before a live trial, require V4–V6 evidence and the existing [trial entry controls](operations.md#trial-entry-and-release). Do not use a successful offline diagnosis to assert unattended ticket closure.

The intended product remains feasible as a bounded workflow. The decisive demonstration is one assignment leading to verified delivery with no avoidable questions, no duplicate record and no authority inferred from the answer. A report-only trial cannot establish permission to edit, deploy or close tickets.
