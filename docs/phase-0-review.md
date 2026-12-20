# Phase 0 review of AI Curator v0.6

**Decision — keep Phase 0 open.** Begin fixture discovery and paper traces. Defer implementation of the scheduler, durable store, automatic consumption and live adapters until their contracts below are settled. The bounded read-only diagnosis is a useful first pilot. It cannot yet demonstrate uninterrupted ticket resolution.

This is an independent static review against the [Phase 0 criteria](implementation-plan.md#phase-0--architecture-and-contract-stabilization). No operator or maintainer approval, deployed capability, runtime test or live trial is claimed. The findings and proposed fixtures below are review evidence. The original checklist stays pending.

## Baseline and coverage

| Repository | Revision | Material reviewed |
|---|---|---|
| ai-curator | `210597f` | Both READMEs, AGENTS, specification, design, architecture, runtime architecture, goal lifecycle, execution semantics, delegation registry, evidence model, capability catalog, operations, integration and implementation plans, upstream changes, integration drift, gap and memory assessments |
| ai-vault | `8ba9b3e` | Developer protocol, cross-skill rules, Cursor harness and journal contract |
| ai-worklog-framework | `dfdf040` | Ticket schema, shared contract, Groovy state, reconciliation and delivery commands, Python state persistence |
| ai-memory-ingester | `ab42a57` | Query entry point, configuration, ticket and memory retrieval, fusion, keys, journal and retrieval tests |

[Original vision](ai-curator.md), [v0.5 assessment](assessment_gaps_v0.5.md) and historical drift remain historical evidence. The review covers all 21 baseline Markdown files. Static checks found 190 resolving current local links, seven parseable integration JSON examples with matching paired identifiers, 73 sequential checklist tasks, 40 acceptance rows and 43 scenario rows. These checks cannot establish whether a trace can legally run. Source paths and line numbers below refer to the pinned revisions.

## Gate results

Pass means the documented design meets that criterion. Fail identifies a contract defect. Blocked means a required binding or decision is missing. **Two pass, three fail and three are blocked.**

| Gate | Finding | Evidence and exit condition |
|---|---|---|
| P01 | Blocked | F4, F5. The local supervisor and resolver are separated. Name the first agent, authenticated control channel and trust providers with deployment and failure behavior |
| P02 | Fail | F2, F3, F7. The host and registry lack an agreed consumption boundary. Define each durable fact, writer and recovery read |
| P03 | Pass | [Delegation rules](delegation-registry.md) and [decision precedence](specification.md) distinguish facts, bounded discretion, guidance, exact authority and uncertainty. Keep enforcement disabled until F3 and F5 close |
| P04 | Fail | F2, F9. General retry rules exist. Bind every operation to an identity and a negative case, including expiring provider keys and shared test effects |
| P05 | Fail | F1, F2. Intake, exhaustion, interruption and resumption lack complete state and event mappings. Preserve the existing stale-owner prohibition |
| P06 | Blocked | F5. Explicit PLAN entry and fallback are present. Resolve the reporting format, turn boundary and deviation path for the exact pilot or mark those transitions blocked in its trace |
| P07 | Pass | [Proof model](evidence-model.md) and [budgets](execution-semantics.md#budgets) require fresh independent verification, reserved reads and transitive invalidation. F4 still blocks the example's delivery proof |
| P08 | Blocked | F4, F6–F8. Capability names and probe rules exist. Assign concrete providers, owners, fixture IDs and disqualifying results for each required dependency |

## Findings that affect implementation

### F1 — Distinguish discovery from accepted goal v1

[Lifecycle intake](goal-lifecycle.md#intake) permits an incomplete draft. `execution-semantics.md:24–30` permits a draft reference. `specification.md:37–50` requires a measurable criterion with a target, verifier, freshness and budget. `integration-plan.md:10–50` returns NEXT_STEP at version zero. It is unclear whether creation and validation have already committed. Two implementations can disagree on both the first legal message and its version.

| Paper trace | Expected behavior | Missing contract |
|---|---|---|
| I1. Explain build 17 and report by service for TEST-1234 | Bind demo, sample-api, development and test-summary. Preserve C1 and C2. Exclude pipeline edits, deployment, ticket closure and external writes. Check PLAN, capabilities and capacity before S1 | Identify the approval record and checkpoint from which NEXT_STEP is legal |
| I2. Pick up TEST-1234 with no measurable requirement available | Bind caller and workspace. Discover permitted evidence. Ask once for the missing deliverable. No fabricated verifier, active goal or business action | Give the draft its own ID, permitted reads, finite discovery limits, pending question, decline and resume rules |

**Proposed decision.** Persist a distinct draft only under authorized storage. Otherwise use ordinary clarification. Commit CREATED and VALIDATING as host events. Bind the approved revision and initial plan on activation. Update the example's expected version or explicitly define a single atomic admission. Reject missing required fields on the active path. Negotiate the v0.6 profile explicitly because goal v1 alone does not distinguish the new lookup and verification limits. Include the supported profile, goal, decision, checkpoint and Worklog versions in a compatibility table. Refuse mismatches before dispatch and preserve ticket-only v2.

### F2 — Define the durable transition protocol

`specification.md:51–71` increments once per accepted transition. `execution-semantics.md:24–54` separates event acceptance, intent, results and proof. The event list does not identify which internal commits advance the checkpoint or how to represent plan acceptance, dispatch intent, timeout and selection consumption. A timer and a valid result can both arrive for version N. Rejecting the second without inspecting its operation can lose evidence. Accepting both deltas can dispatch twice.

The proposed rule uses one owner-checked transaction per accepted state change. Record the event ID, canonical input digest, expected and committed versions, owner token, disposition, resulting state and budget delta. Define non-advancing receipt and heartbeat writes separately. Journal a late observation once, correlate it to the original attempt and evaluate it under a fresh current-owner event. Never replay a stale proposed delta. Cancellation suppresses unsent work. Reconcile any previously committed intent even after termination.

| State walked | Allowed example | Illegal or underspecified case to settle |
|---|---|---|
| CREATED | Begin validation | Direct dispatch forbidden. Define invalid draft handling |
| VALIDATING | Activate, clarify, block or reject | Cannot activate with missing evidence provider. Define pause during validation |
| ACTIVE | Schedule a ready step or enter recovery, verification, wait, block or pause | A held branch cannot dispatch. Specify when an exhausted pool ends the run |
| RECOVERING | Resume after reconciliation or approved replan, wait, block or pause | Operator reply alone cannot clear an unknown effect |
| WAITING_EXTERNAL | Verified wake, recovery, block or pause | Cancel invalidates the timer. A late receipt can only update reconciliation history |
| WAITING_OPERATOR | Revalidate changed scope, resume valid work, block or pause | Preserve reason and prior holds. A reply must not bypass recovery or verification |
| BLOCKED | Revalidate changed constraints, reconcile or pause | No automatic retry of unchanged failure |
| PAUSED | Authenticated resume through validation | Deadline still applies. Resume cannot replenish attempts |
| VERIFYING | Complete, reopen work, wait, recover or block | Define pause and cancellation racing the last proof. Never complete after invalidation |
| COMPLETED | Append linked correction if later disproved | No terminal rewrite or resumed dispatch |
| REJECTED, CANCELLED, EXHAUSTED | Linked receipts only. New work requires new authority | Make exhaustion an explicit global edge alongside cancellation. A lost lease stops only the worker |

Close with a state × event table specifying guarded exits, rejected events, pause behavior, owner takeover and terminal precedence. Test identical duplicates, ID collisions, both arrival orders, an old owner attempting STOPPED and restart at every commit boundary.

### F3 — Make grant consumption recoverable across two stores

`delegation-registry.md:3–11,21–29` describes read and validation access, conditional reservation, immediate revocation and an already consumed decision. `operations.md:22` also requires a host pre-use receipt. Reservation, commitment and release have different consequences. A crash or revocation between them currently has no unique expected disposition.

| Fact | Proposed sole writer | Recovery behavior |
|---|---|---|
| Grant versions, revocations and authoritative consumption status | Registry service. Only authenticated operator administration changes grants | Conditional reserve, finalize and status lookup by consumption ID. Serialize finalization with revocation and expiry |
| Pending choice, pre-use receipt, release and actual outcome | Runtime under current fence | Persist pending receipt before finalization. Recover by querying the same ID. Quarantine uncertain release and never send twice |
| Effect and delivery observations | Provider owns external truth. Runtime records linked evidence | Reconcile by operation and target. A consumed preference cannot prove execution |
| Ticket state, board state and conversation | Worklog, Jira and Vault respectively | Re-read authoritative state. Store references in the run without duplicating a turn |

Define finalization as the consumption point. Revocation before it rejects the pending choice. Afterwards retain historical consumption and recheck all dependent permissions. Separate the service's limited consumption API from grant administration. Require an independently protected latest revision or fail closed after restore. Test revocation and loss of acknowledgement on each side of finalization, including a failed trace writer. Keep guidance-only access available under its own permission.

### F4 — Make the pilot observable and affordable

`integration-plan.md:21–32,54–59` requires observed chat delivery and reserves two final checks. `capability-catalog.md:19–24` names a reviewer but leaves the transport unspecified. If the sole terminal reply contains both the summary and the completion claim, the host cannot observe delivery before that claim.

The following paper trace assumes F5 has cleared and the providers are verified.

1. Admit I1. Bind log, source revision, delivery channel, independent verifiers and their costs. Persist the plan and reserve all mandatory final observations.
2. On timeout apply the Vault deviation rule first. Continue only if the resulting plan and policy permit retry. Resolve service ordering through a scoped v3 rule without inventing a Worklog decision. A grant answers only that choice.
3. Correlate log and source for C1. Send the reviewed report once through a permitted channel. Capture an independently observable message ID, destination, content revision and timestamp for C2. Resume on the receipt without asking for confirmation.
4. Revalidate every proof dependency, scope, authority and fence. Issue the completion receipt and report actual board state separately. The supervisor must be running or explicitly restarted to process a wake.

**False-completion control.** Replace the source revision after diagnosis or drop the delivery acknowledgement. Invalidate C1 and dependent report proof on revision change. On missing acknowledgement reconcile the original send. A draft, high progress score or plausible latest message cannot close C2. If the channel cannot expose delivery, block C2 or obtain approval for a different objective.

Reserve by required live source, as specified in execution semantics. Two criteria do not guarantee two reads. With four verification reads, two initial and two final observations fit only if each composite observation covers all its current dependencies and no extra reconciliation is required. List actual calls, pools, mandatory reserves and deadlines before admission. Reject an unaffordable trace. Distinguish dispatch exhaustion with reserved proof remaining from a hard deadline.

## Upstream review and pilot blockers

### F5 — Vault mode, writes and turn ownership

`skills/developer-protocol/SKILL.md:12–48,59–61`, `skills/CROSS_SKILL_INTEGRATION.md:74–82,105–115,129` and `harness/cursor/rules/worklog-chat-memory.mdc:10–11` govern the proposed [pilot](upstream-changes.md). Starting in an explicitly established PLAN resolves the initial mode question only.

| Proposed action | Current disposition | Required evidence |
|---|---|---|
| Start in RESEARCH or use a saved ticket mode | Restrict to permitted observation. Ask for the real transition when needed | S11 must count that interaction |
| Create SQLite store, receipts or registry records | Block live writes pending explicit governance. R-29 and R-31 exceptions cannot be borrowed | Vault owner identifies authorized actor, paths and applicable write gate before first persistence |
| Inspect logs, choose parser and service order | Only specifically allowed reads and technical discretion. Confirmation by default | Approve exact PLAN reads, discretion, v2 grouping and v3 ordering independently. Uncertainty still follows required prompts |
| Retry unexpected API failure | Apply R-02 immediately, even when retry capacity remains | Trace approved recovery in PLAN or stop for the required approval. Never infer EXECUTE |
| Send summary and subsequent completion | Block until the PLAN checklist, response format, attribution, sweep, synchronization and recording obligations can coexist | Define each user-visible turn, including delivery and follow-up. Prove one recording per required turn and recheck state after R-29 |
| Edit, deploy or close Jira | Outside I1 | Separate approved workflow, actual external observation and closeout checks |

Select one foreground supervisor and one authenticated adapter for the first trial. Name who can issue pause, resume, cancel and operator replies, how identity survives restart and what happens on disconnect. A local foreground process cannot guarantee unattended progress while stopped.

### F6 — Cross-repository producer identity

Worklog `schemas/ticket-state.schema.json:192–197` permits `claude` and `cursor` for session tool. Worklog `shared/journal-writer-contract.json:27` and Vault `skills/worklog-chat-memory/references/journal-writer-contract.json` also list `antigravity` for journal origin. Neither vocabulary names the proposed supervisor. Ingester `lib/JournalEvent.groovy:26` requiring a string does not establish end-to-end acceptance.

Prefer a supported host that genuinely owns the conversation. Keep the supervisor ID in private receipts. If a standalone CLI must originate sessions or turns, coordinate versioned producer and consumer changes first. Test valid, unknown and mismatched producers through the entire route. Never impersonate an IDE or infer rejection solely from the declared lists.

### F7 — Worklog state integrity, concurrency and exit status

Paths below use `groovy/src/main/groovy/ai/worklog/framework/`.

- `core/JsonFiles.groovy:9–20`, `core/StateManager.groovy:14–31` and `commands/StateCommands.groovy:26–34` distinguish existence imperfectly from validity. A parse failure can produce an empty map. A non-map root can yield a fresh default state. An apparently valid empty decision list therefore needs provenance. Require strict producer validation or a verified read path. Missing, malformed, synthesized and unsupported state must fail closed. Only verified empty state can support the v2 no-open-decision result.
- `core/StateManager.groovy:61–66`, `core/JsonFiles.groovy:21–39` and `python/src/ai_worklog_framework/state/manager.py:133–147` show replacement and timestamp handling. File replacement alone gives no conditional update guarantee. Keep Worklog as writer, bind reads to a revision and exercise S08 before and after R-29. A runtime lease cannot exclude an independent Worklog writer. If conditional mutation becomes necessary, require an upstream precondition or block it.
- `commands/ReconciliationCommands.groovy:69–80` can emit structured findings before a nonzero exit. Preserve bounded validated JSON alongside exit status. Distinguish contradiction from unavailable evidence and process failure. `DeliveryCommands.groovy` and `CloseoutCommands.groovy` provide local reports. Require authoritative structured observations for external claims. Preserve the Groovy-only service boundary.

### F8 — Ingester can hide source failure behind an empty or partial result

`03_query_memory.groovy:19` invokes `lib/Config.groovy:400–404`, which can create a missing data directory. `lib/TicketRetrieval.groovy:199–204` returns an empty list for a missing database and opens a normal SQLite connection otherwise. An array alone cannot distinguish a valid zero-hit query from a missing required source. A surviving database can return plausible partial evidence.

| Observation | Required resolver behavior |
|---|---|
| Verified workspace, all required sources healthy, valid empty result | NO_MATCH when no independent eligible evidence remains |
| Wrong root, missing required database, unreadable schema or failed required query | Prevent creation or fallback to another path. Return FALLBACK for unavailable required evidence |
| Authorized subset with known incomplete conflict coverage | Exclude unsupported claims and suppress automatic use. Allow confirmation only for an independently eligible proposal |
| Stale derivative, key collision or foreign workspace | Exclude affected support. Quarantine ambiguous identity and prevent disclosure |

Require a non-creating probe and a read-only query guarantee tied to the same dataset and snapshot. A preflight alone cannot cover removal between check and open. If the launcher cannot establish this, require an upstream read-only option and per-source health evidence or disable the affected integration.

Retain S01–S03. `lib/TicketRetrieval.groovy:61` emits `authoritative` while `lib/MemoryRetrieval.groovy:288–298,550–553` distinguishes pool grouping and row labels. Inspect `lib/SignalFusion.groovy:127` and test a previously fresh child under a stale capsule. An already stale input in `tests/test_retrieval_suite.groovy` cannot establish propagation. Preserve original keys through `TicketKey.groovy` and `WorklogEmitter.groovy`, deduplicate by source lineage and test contrary evidence beyond the top 20. These are source-level risks pending reproduction or equivalent exclusion evidence.

### F9 — Complete the operation and release matrices

The [execution rules](execution-semantics.md) give six useful classes. Add the following negative controls to the fixture manifest. The IDs here are proposed review cases, outside the existing 43.

| Case and owner | Identity and fault | Expected result |
|---|---|---|
| Q1. Runtime read adapter | Same source, revision and input after deterministic failure | No unchanged retry. Charge failed calls and honor deadline |
| Q2. Test adapter | Sandbox ID and target revision, unexpected shared write | Hold, reconcile as effect, no automatic rerun or unowned cleanup |
| Q3. Repository adapter | Base revision and patch identity, concurrent user edit | Preserve change, re-evaluate diff, no blind reapply or rollback |
| Q4. Provider adapter | Logical operation, provider key and validity window, acknowledgement lost then key expires | Reconcile authoritative status. No fresh key or resend while uncertain |
| Q5. Delivery adapter | Destination, message identity and content revision, two similar remote results | Hold C2, no duplicate send or inferred success |
| Q6. Approval owner | Production target and approval revision, cancellation after preparation | Suppress unsent request. Reconcile possible dispatch. No automatic replay or compensation |

`operations.md:18` requires release evidence ahead of the controlled pilot while its evaluation section includes live trial results. Separate entry evidence from release evidence. Before trial require frozen labels, deterministic offline results, approved policy, scoped grant, trace health, rollback readiness and measured thresholds. After trial require the actual paired runs, no-prompt result, recovery, escalation and rollback evidence. Preserve the existing zero-tolerance gates, feedback limits and Phase 1 baseline to Phase 3 threshold sequence.

## Phase 0 disposition and next decisions

Each row names the proposed accountable role. Owners still need to accept these assignments. Use the pinned revisions above for these paper traces and record separate sanitized observations for future executions.

| Checklist | Review evidence | Required next decision or fixture |
|---|---|---|
| 0.1–0.2 | Runtime boundary sound, deployment conditional | Runtime and Vault owners select agent, storage authority, secure clock, restore marker and control channel. Probe loss of each, F3–F6 |
| 0.3 | I1 and I2 | Contract owner freezes draft, activation and version negotiation, F1 |
| 0.4–0.5 | State walkthrough and competing events | Runtime owner freezes transition table, ledger and takeover traces, F2 and S09 |
| 0.6 | Guidance versus reservation | Registry owner tests revocation, crash and restore, F3 and S04/S10 |
| 0.7 | Most restrictive intersection, L1 default and forced confirmation retained | Vault owner verifies S05 and denial without inspecting grants |
| 0.8 | Conditional PLAN matrix | Vault owner signs or blocks each pilot action, F5 and S11 |
| 0.9 | Writer matrix and producer mismatch | Worklog and Vault owners capture malformed state, R-29 race and single-turn provenance, F6–F7 |
| 0.10 | Six proposed negative controls | Adapter owners bind Q1–Q6 to supported operations. Explicitly disable unsupported classes |
| 0.11–0.12 | Lineage, collision, stale child, coverage and budget | Ingester owner captures S01–S03 plus missing, partial and healthy-empty datasets. Runtime owner costs S06–S07 |
| 0.13 | [Capability inventory](capability-catalog.md) reviewed | Worklog owner captures state, reconciliation, delivery, closeout and build metadata. Agent owner captures Git and sandbox tests. Pilot owner names log source, delivery channel, independent diagnosis and report verifiers. Runtime owns goal receipt. Require probe, version, limits and failure fixture for each |
| 0.14 | Conditional success and false-completion control | Pilot owner supplies trusted delivery observation and costed proof trace, F4 |
| 0.15 | Deterministic thresholds and feedback fields present | Evaluation owner splits entry and release records, freezes dataset and metric definitions, exercises S12 and records blocked samples |

**Recommended order.** First settle F1–F3 with the operator and maintainers. In parallel collect sanitized fixtures for F4–F8 and classify exclusions under F9. Then reconcile the specification, examples, implementation plan, upstream plan and drift log in one contract revision. Re-score P01–P08 before closing Phase 0. Live upstream fixes may remain later gates if their design has an identified owner, a testable interface and an explicit disabled path.

The immediate product milestone remains a bounded, authorized goal reaching verified delivery with zero avoidable interruptions. A successful reporting pilot would establish that limited claim. It would leave permission for ticket edits, deployment and closure to their own workflows.
