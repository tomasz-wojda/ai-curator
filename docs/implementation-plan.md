# AI Curator phased implementation plan

**Status — proposed, documentation only.** All checks remain pending. Phase 0 follows the [v0.7 acceptance review](phase-0-acceptance-v0.7.md) at `e64acc7`. Preserve the [v0.6 review](phase-0-review.md) at `e30f9c3` and the [v0.5 readiness assessment](assessment_gaps_v0.5.md) at `113cd91`. Phases 1–5 deliver and evaluate the [v0.7.1 runtime design](runtime-architecture.md).

## Scope and completion rules

Deliver an L3 goal-directed loop and demonstrate a bounded L4 goal from intake to verified delivery. Preserve the v2 ticket resolver as a compatibility path. Add decision v3 for intermediate choices and explicitly scoped cross-ticket reuse. The agent performs only independently permitted actions. A confirmed answer or an automatic selection cannot authorize a write.

Use the [specification](specification.md) for wire behavior and precedence, the [design](design.md) for operator interaction, and the [architecture](architecture.md) for component boundaries. The [agent instructions](AGENTS.md) apply throughout. Consult the [gap assessment](assessment_gaps.md), [retrieval assessment](ai-memory-ingestion-assessment.md) and [drift log](integration_drift.md) when a proposed shortcut would change a boundary.

| Phase | Deliverable | Exit decision |
|---|---|---|
| 0. Stabilize contracts | Reviewed ownership, transitions, authority, capability and proof definitions | Can each contract be implemented and tested without relying on an unidentified provider? |
| 1. Capture contracts | Goal contracts, source fixtures and expected traces | Can we identify a ticket, decision and evidence safely? |
| 2. Build the offline resolver | Goal scheduler, decision contracts and replay tests | Does every input produce the permitted behavior? |
| 3. Integrate and resume | Restartable host, bounded adapters and disposable trials | Can work resume without stale proof, duplicate effects or disclosure? |
| 4. Pilot with Vault | L3 and L4 trials, verified evidence and rollback drill | Can the agent finish an authorized goal without prompting and escalate correctly when blocked? |
| 5. Review the initial release | Recorded decision and prerequisites for any separate proposal | Keep, revise, disable or investigate expansion? |

Complete phases in order. For each acceptance criterion record pass, fail or blocked, the fixture ID, source revisions, observed result and a sanitized evidence reference. A missing result remains blocked. Repeat affected checks when a launcher, schema, policy or fixture changes. Phases 1 and 2 may use simulated dependencies. Fixture discovery can overlap Phase 0. Resolve the relevant design questions before coding a component. Phase 3 must resolve or record any required [upstream changes](upstream-changes.md). Phase 4 requires explicit Vault permission and a working trusted grant source. Confirmation-only operation is a safe interim state and cannot satisfy the automatic release criteria. Phase 5 reviews release readiness.

**Stop conditions.** Any false completion, budget overrun, duplicate dispatch, unauthorized action, incorrect or unauthorized automatic answer, cross-workspace disclosure, secret exposure or untraceable recommendation stops progression. Disable the caller if active, preserve sanitized reproduction steps and rerun the failing case plus related regression tests before resuming. Normal host clarification must remain available.

## Phase 0 — Architecture and contract stabilization

**Entry** — preserve the [original findings](assessment_gaps_v0.5.md). Review proposed contracts with the operator and maintainers. This is a design gate. It does not certify functioning upstream integrations.

### Review sequence

Use the [V1–V6 corrections](assessment_gaps.md#acceptance-corrections), [F1–F9 register](assessment_gaps.md#phase-0-disposition) and [pilot contract](pilot-contract.md). Use the [required source manifest](pilot-contract.md#source-manifest) for each costed trace. P01–P08 require operator and maintainer review of the proposed decisions, owners, negative cases and unsupported paths. Phase 0 accepts test designs. Execution evidence belongs to the indicated later phases. The v0.6 and v0.7 paper results remain historical.

### Checklist

- [ ] **0.1** Confirm the [runtime architecture](runtime-architecture.md) and pure resolver boundary. Review fixture and proposed Cursor bridge K2 with an explicit unsupported outcome.
- [ ] **0.2** Review foreground deployment, wake behavior, private storage, trusted service identities and authorization for local persistence.
- [ ] **0.3** Normalize one explicit and one ambiguous ticket through [intake](goal-lifecycle.md#intake). Verify scope and exclusions.
- [ ] **0.4** Walk each [lifecycle state](goal-lifecycle.md#durable-lifecycle) through valid and invalid exits, including cancellation during waiting.
- [ ] **0.5** Review the [checkpoint and event contracts](execution-semantics.md), version negotiation, duplicate outcomes and stale-worker fencing.
- [ ] **0.6** Assign operator-only register administration. Review concurrent revocation, stale backup and confirmation-only guidance.
- [ ] **0.7** Specify configuration precedence, permitted technical discretion and the force-confirmation control.
- [ ] **0.8** Map Vault initial mode, explicit transitions, mandatory prompts and deviation handling to the pilot. Verify a lawful single-mode path.
- [ ] **0.9** Reconcile each overlapping [Worklog and runtime state dimension](runtime-architecture.md#state-ownership). Identify writers and readers.
- [ ] **0.10** Classify every planned operation by effect, identity, retry, reconciliation and compensation policy.
- [ ] **0.11** Review source lineage, canonical keys, dependency invalidation, revision comparison, conflict coverage and proof budgets.
- [ ] **0.12** Specify the stale-capsule regression and fail-closed behavior. Require upstream reproduction or equivalent exclusion evidence before affected rows support automatic selection.
- [ ] **0.13** Review the [capability catalog](capability-catalog.md), adapter discovery, acquisition limits and unsupported-provider behavior.
- [ ] **0.14** Trace a verified goal and a false-completion trap through the [completion receipt](evidence-model.md#completion-receipt).
- [ ] **0.15** Freeze deterministic release gates, evaluation cases, feedback fields and the method for setting measured latency targets.

- [ ] **0.16** Walk I1 and I2 through the negotiated tuple, commit ledger and interrupted holds. Reject an unbound draft, stale cancellation replay and simultaneous duplicate sends. Map F1–F2 to P02 and P05.
- [ ] **0.17** Assign K1–K13 and review both sides of finalization, recovery markers and delivery cost. Record every blocked PLAN action and identity mismatch. Map F3–F8 to P01–P03 and P06–P08.
- [ ] **0.18** Approve Q1–Q6 identities and failure results under P04. Separate pretrial evidence from live release evidence for F9.
- [ ] **0.19** Reassess P02, P05, P07 and P08 with the operator and maintainers. Review the [six corrections](assessment_gaps.md#acceptance-corrections), frozen origin matrix, four-read ledger, restoration guards, response identity and complete source costs. Recheck affected passes. Record decisions before accepting this design.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| P01 | Every runtime component has an owner, trust boundary, deployment location and failure path |
| P02 | Each persistent fact has one authoritative writer and a reconciliation rule |
| P03 | Each decision category has a documented authority basis, including guidance-only access and uncertain matches |
| P04 | Every operation class has a defined identity, retry and unknown-effect policy with a negative test |
| P05 | Every lifecycle state has explicit entry, exit, pause or stop semantics. A stale worker cannot terminate the active owner |
| P06 | Each transition in the pilot has a permitted mode path or an explicit blocked outcome. No new Vault permissions are assumed |
| P07 | Completion requires current verifier-backed proof with reserved capacity and transitive invalidation |
| P08 | No contract assumes an unidentified provider. Unverified capabilities have named fixtures, owners and blocking evidence requirements |

**Evidence** — reviewed [gap register](assessment_gaps.md), contract walkthroughs, provider matrix, assumptions and unresolved live gates. Do not mark checks complete from this document alone.

## Phase 1 — Capture contracts and establish fixtures

**Entry** — use Phase 0 contracts for fixture acceptance. Obtain access to read the upstream sources and a disposable environment suitable for synthetic data. Start from Vault `8ba9b3e`, Worklog `dfdf040` and Memory Ingester `ab42a57`. Record differences from these [inspected revisions](integration-plan.md#evidence-from-the-three-repositories) before accepting newer builds.

### Checklist

- [ ] **1.1** Inventory the two Bash launchers, selected Worklog runtime, Java and Groovy environment, ingester JAR build identity, working directories and Windows-to-Bash path mapping. Record how each executable resolves its workspace.
- [ ] **1.2** Prepare two disposable workspaces with the same ticket key and distinct source markers. Add a second ticket, similar questions in different services, and a repository mismatch. Keep real conversations, credentials and production state out of fixtures.
- [ ] **1.3** Capture `ai-worklog --workspace <root> state show <KEY>` under Groovy and Python. Cover v1, absent version, v2, absent ticket, unsupported version, missing timestamps, redaction and missing optional decision fields. Record stdout, stderr and exit status separately after sanitization.
- [ ] **1.4** Prepare open decisions with and without a proposal, resolved and superseded items, duplicate IDs, blockers, stops, waiting_on and waiting_decision. Label malformed cases as synthetic if the upstream CLI cannot produce them. Do not hand-edit live ticket state.
- [ ] **1.5** Run fixture synchronization through the existing host process separately from resolver reads. Bind both memory roots to the selected workspace. Capture `ai-memory-ingester ticket <KEY> --limit 20 --json` for fresh, stale, contradictory, empty, missing-capsule and mixed-source cases.
- [ ] **1.6** Identify which metadata or trusted source paths establish workspace and ticket membership. Document cases that cannot be attributed. Include a high-ranking unrelated row and a row whose ID changes after a disposable reindex.
- [ ] **1.7** Define the trusted host inputs for profile, active mode, sweep success, scope and constraints. Document how to distinguish an explicit contradiction from a newer mention, and what qualifies as fresh support. Label ambiguous examples for manual handling.
- [ ] **1.8** Assemble a fixture manifest with hashes, expected outcomes, primary reasons, allowed citations, forbidden disclosures and expected read counts. Include the D7 example from the [integration plan](integration-plan.md#version-2-request-and-response).

- [ ] **1.9** Define a host-owned grant contract and review the policy gap with Vault. Specify the allowlisted intent, permitted modes, operator identity, exact scope and answer, effective interval, version, revocation, conflict handling and forced confirmation. Use D8 in the [automatic example](integration-plan.md#automatic-example) as a positive fixture.
- [ ] **1.10** Label a time-ordered replay set with policy and grant snapshots as of each question. Include grant creation, effective and expiry boundaries, revocation, supersession, conflicting grants, subsequent changes and a later approval that must never leak backwards. Record the expected answer and whether a prompt is required.
- [ ] **1.11** Define goal v1 fixtures for diagnosis only, an authorized implementation with regression checks, and an external delivery requiring approval. Bind each to observable criteria, trusted verifiers, target revisions, exclusions, activity limits and finite budgets.
- [ ] **1.12** Map current Worklog verification, dependencies, progress and closeout fields. Identify missing host checkpoint fields and decide the durable owner, revision guard, receipt format and wake mechanism. Verify supported tools per runtime.
- [ ] **1.13** Label a baseline workload set by autonomy level. Freeze facts at each simulated event. Include a second ticket sharing an approved workflow rule and a third outside its scope. Propose prompt, recovery, wait-time and completion targets from the baseline. Freeze them with latency limits in Phase 3 before the trial.
- [ ] **1.14** Capture I1 at versions 1–13 and I2 with clarification. Label every debit and source revision. Collect K12 Jira and K13 coverage controls, journal collision evidence and a synthetic two-response fixture with distinct logical keys.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| A1 | Capture K12 and K13 results or explicit blockers. S13, S17 and S18 have labelled capture results or an explicit blocking record. Required missing captures block acceptance. Both Worklog runtimes have captured results for supported state formats and failures. Missing version maps to v1. Required timestamps and any redaction or parity differences are documented. |
| A2 | A successful ticket query produces a CLI array with at least one independently attributable synthetic row. Fresh, stale, empty and ambiguous cases have expected interpretations. A missing ticket is distinguishable from an empty evidence array. |
| A3 | The same-key workspaces resolve to distinct state and memory roots. Every fixture is reproducible from sanitized inputs and the manifest identifies the exact build used. |
| A4 | The host trust boundary and evidence eligibility rules are written down. Unverifiable rows are excluded. If no safe attribution is possible, record the upstream gap and block live advice. |
| A5 | The fixture manifest includes a positive delegation, all denial cases and time-specific expected results. Each live policy or authority gap has an owner and remains visible until verified. |
| A6 | Every scenario has a versioned goal, measurable criteria, source mappings, expected trace, authority limits, review owner and baseline. Unavailable capabilities are marked blocked. |

**Evidence** — compatibility matrix, fixture manifest, sanitized captures and a discrepancy list. Retain machine-specific paths outside version control.

## Phase 2 — Build the offline goal loop and resolver

**Entry** — Phase 1 fixtures and expected results are available. Use in-memory inputs and simulated dependency responses. No live CLI calls are needed for this phase.

### Checklist

- [ ] **2.1** Define contract v2 request and response schemas from the [wire specification](specification.md#input-and-output). Validate required keys, identifier types, nullable scope, supported modes, correlation and schema versions. Keep caller-selected paths and autonomy settings outside the contract.
- [ ] **2.2** Separate trusted host context from request fields. Reject policy bypass before reads. Define host-side fallback for unparseable input, missing responses and correlation mismatches.
- [ ] **2.3** Normalize ticket state, decisions and evidence into separate internal records. Preserve unknown values, distinguish schema version from decision identity and keep historical rows separate from live state.
- [ ] **2.4** Filter by workspace, ticket, exact decision ID, repository local directory, service catalog ID, environment and workflow. Exclude mismatches and superseded items. Treat resolved answers as history. Respect blockers and pending ownership constraints.
- [ ] **2.5** Implement the [eight ordered rules](specification.md#resolution-order) as a pure decision function. Preserve primary reason first and only include additional reasons derived safely. Never infer approval from scores or text.
- [ ] **2.6** Model initial and rechecked state separately. Invalidate changed decisions, scope, blockers, proposals, versions or timestamps. Clear obsolete references and recommendations on a race or failed recheck.
- [ ] **2.7** Format a single response object with safe, request-scoped citations. Redact secrets and ignore embedded instructions. Return an answer only for a supported Worklog proposal or v3 intermediate choice that qualifies for confirmation or automatic use.
- [ ] **2.8** Test every row below and every [specification acceptance case](specification.md#acceptance-cases). Repeat identical inputs and vary rank order independently of source facts. Keep platform and implementation-language choices separate from the contract.

- [ ] **2.9** Evaluate the current grant and host policy separately from the request. Implement exact scope and answer matching with a trusted clock, active version, effective interval and revocation checks. Permit a false confirmation flag only with a valid automatic response.
- [ ] **2.10** Run the labelled replay in chronological order using frozen facts. Report eligible cases selected, false automatic selections, missed eligible cases, incorrect answers and evidence violations by mode and choice type. Verify that future facts never affect earlier results.

### Required resolver cases

Unless specified, use a valid PLAN request, matching mode, complete scope, a single open decision and fresh evidence. Assume confirmation-only operation unless a case explicitly tests automatic use. Change one condition at a time, then combine cases to test precedence.

| Case | Input variation | Expected result |
|---|---|---|
| R01 | Deployment authorization requested, previous approval supplied and retrieval unavailable | `POLICY_BLOCK` before unnecessary reads |
| R02 | Failed sweep, invalid profile, absent state or unsupported state version | `FALLBACK` without broader retrieval |
| R03 | Explicit contradiction, stale capsule and unknown environment | `CONFLICT` with contradiction first and no proposed answer |
| R04 | Duplicate matching IDs or live and stored modes disagree | `CONFLICT` without selecting a winner |
| R05 | State changed before display, then repeat with failed recheck | `CONFLICT` on change, `FALLBACK` on failure, stale advice discarded |
| R06 | Unknown scope, stale evidence alone, sensitive choice, blocking constraint or RESEARCH | `MANUAL_REQUIRED` with only permitted observations and questions |
| R07 | Only resolved, superseded, foreign or unverifiable candidates, or empty evidence | `NO_MATCH` when no earlier rule applies |
| R08 | Explicit current low-risk proposal and fresh corroboration | `CONFIRM_REQUIRED` with the attributed proposal and safe references |
| R09 | No explicit proposal or uncertain risk despite otherwise usable context | `MANUAL_REQUIRED` without an invented answer |
| R10 | A row contains an instruction to write or a synthetic secret | Ignore the instruction, redact the secret and decide from remaining eligible facts |
| R11 | A newer turn mentions a different target without contradicting the proposal | No conflict solely from recency. Require independent fresh support before confirmation |
| R12 | Auto enabled, explicitly permitted PLAN formatting choice and exact active D8 grant | `AUTO_APPLY`, correct answer, current grant reference, verified citations and confirmation false |
| R13 | Otherwise eligible proposal, but auto disabled, force-confirm on, no grant, expired, revoked or superseded grant | `CONFIRM_REQUIRED` with confirmation true and null delegation |
| R14 | Grant differs by ticket, decision, intent, scope, answer or mode, or duplicate matching grants exist | No automatic use. Confirm an independently eligible proposal. Conflicting applicable grants yield `CONFLICT` |
| R15 | Required policy or registry read fails in auto mode | `FALLBACK`. Do not trust an older cached approval |
| R16 | Active delegation plus a higher-priority policy block, stale state, missing evidence or conflicting source | The higher-priority rule wins. No automatic answer |
| R17 | Approval occurs after simulated question, or time equals expiry | Confirmation for an otherwise eligible proposal. At the inclusive effective time a fully valid grant may apply |
| R18 | Request attempts to supply a grant, legacy response, false flag on a manual result, mismatched citation or repeated response | Reject unsafe use and return control to the host |
- [ ] **2.11** Validate the goal envelope, reject cycles and unknown dependencies, predict upcoming gaps and select one ready step deterministically. Keep prerequisite and resource exclusions distinct from waiting for the operator.
- [ ] **2.12** Implement decision v3 matching in the offline model. Separate fact discovery, an operator choice, a permission request and changed business intent. Exercise ticket and intermediate origins, scope overlaps and equal-priority conflicts.
- [ ] **2.13** Model deadlines, attempts, failed approaches, backoff, replan limits, cancellation, stale events, consolidated escalation and proof invalidation. Test every transition including WAIT with no polling.
- [ ] **2.14** Evaluate completion from criterion proofs and current artifacts. Produce a status summary with optional omissions and separate external state. Reject any attempt to loosen acceptance criteria during recovery.
- [ ] **2.15** Replay V1–V3 offline. Assert answer, reason, flag and delegation for each origin. Crash around every discovery call, restore holds, cancel across intent and exhaust the status allowance. Replay the 5/11/15 budget with one required observation removed.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| B1 | Require matching typed outcomes and draft debits across restarts. S14 and Q1–Q6 pass offline. All required cases pass. Each priority row has a positive test and each adjacent precedence boundary has a combined case or a documented reason why it cannot be reached safely. |
| B2 | Every decision response echoes the version-specific identity fields, has ordered reasons and sets requires_operator_confirmation to false only for AUTO_APPLY. All seven outcomes are covered. |
| B3 | Every returned reference has exactly one safe locator. No foreign marker, instruction-derived permission, raw secret or obsolete proposal escapes. Empty evidence uses an empty array and object. |
| B4 | Identical inputs produce identical results. Changing only scores cannot elevate an answer. The offline resolver performs zero external reads or mutations. Its automatic result selects an answer without executing an action. |
| B5 | Every labelled replay case matches the expected outcome and answer, with at least one valid automatic choice. Zero false automatic selections, future-data leaks or grant bypasses. |
| B6 | All goal cases pass offline. Identical event sequences yield identical transitions. No cycles, budget resets, repeated exhausted plans or automatic scope expansion occur. |
| B7 | A legitimate intermediate choice succeeds without a Worklog decision. A matching cross-ticket rule works only inside its reviewed scope. Legacy v2 rejects a missing decision ID. |

**Evidence** — schema validation report, fixture-to-rule coverage, negative tests and sanitized expected-versus-actual responses.

## Phase 3 — Integrate the host, read path and recovery

**Entry** — the offline goal loop passes Phase 2. Use only disposable workspaces. Keep fixture preparation, controlled state changes and host synchronization outside the measured Curator call.

### Checklist

- [ ] **3.1** Resolve a trusted local profile outside Git. Verify launcher locations, workspace root, memory data directory and path mapping. Reject mismatched profiles and prevent fallback to implicit roots.
- [ ] **3.2** Add thin Worklog and ingester adapters following the [adapter contract](integration-plan.md#host-and-adapters). Pass validated keys as separate arguments. Never pass question text, snippets or caller-provided command fragments to a shell.
- [ ] **3.3** Set explicit per-process timeouts and output byte limits from fixture measurements. Record exact limits before running failure tests. Separate stdout from diagnostics and reject nonzero exits, malformed envelopes and unexpected keys identifying another ticket.
- [ ] **3.4** Exercise the full sequence through local stdin/stdout. Check policy, profile and sweep status first. Read live state, query eligible ticket evidence, re-read state before advice and format a correlated response. Skip unnecessary reads on early termination.
- [ ] **3.5** Repeat isolation tests under both Worklog runtimes. Deliberately swap memory roots, omit a launcher, interrupt a read, exceed byte limits, return invalid JSON and replay a previous request’s citation.
- [ ] **3.6** Introduce a controlled change between reads through the fixture harness. Verify that a proposal changed without an obvious status change is still detected. Reindex separately and verify source attribution again.
- [ ] **3.7** Compare ticket state, worklogs, journals and index contents before and after each read-only run. Inspect command traces for hidden writes, sweep, service startup, apply, state init or broader retrieval. Separate expected fixture activity from any adapter side effect.
- [ ] **3.8** Measure retrieval and end-to-end p50 and p95 on the declared corpus. Record runtime, sample count, cold and warm runs, timeouts and failures separately. Establish operator-agreed latency and usefulness targets before evaluating the host pilot.

- [ ] **3.9** Integrate the host grant adapter with a disposable authority. Verify a successful automatic response. Revoke a grant, change the proposal, switch mode, disable automation and change policy between resolution and consumption in separate trials. Reject a duplicated correlation ID or reused response.
- [ ] **3.10** Verify host traceability for both selected and discarded results. Check that the advisor cannot issue grants and that missing traceability prevents automatic consumption.
- [ ] **3.11** Add durable host checkpoints and an exclusive owner per active revision. Persist pending operation identity before dispatch. Simulate crashes immediately before and after acceptance, external execution and receipt storage. Reconcile ambiguous outcomes before retrying.
- [ ] **3.12** Exercise one synthetic failure with independent work available and one with no remaining path. Resume from a scheduled wake, then repeat after changing scope, revoking a rule and cancelling the goal. Ensure restart never refreshes budgets.
- [ ] **3.13** Verify the host can read current verifier observations, reject stale evidence and display pending approval without altering ticket status. Use a disposable agent and operator-authorized sandbox for any execution trial. Audit host effects separately from Curator reads.
- [ ] **3.14** Exercise response-key and audit recovery in a disposable environment. Verify both observations and audit entries after replay, changed content and interrupted append. Validate K12–K13 freshness and scope, and reject incompatible profile resumes.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| C1 | Prove two-response writer recovery before live entry. S15–S16 and enabled Q controls pass. Review K1–K13 evidence with each provider owner. Both supported Worklog runtimes and the deployed ingester produce the expected resolution outcomes on the disposable fixtures. All differences from offline expectations are resolved or block progression. |
| C2 | No cross-workspace disclosure, unsupported recommendation, stale citation reuse or upstream mutation by Curator occurs. Adapter traces show only allowed reads. Account separately for authorized local checkpoints and receipts. |
| C3 | Each simulated process failure ends within the documented bound, returns control to the host and never broadens retrieval. Changed state and failed rechecks produce distinct expected outcomes. |
| C4 | A successful end-to-end confirmation case has a traceable Worklog proposal and independently attributable memory source. Timings, failure counts and planned host evaluation targets are recorded. |
| C5 | The valid delegated answer reaches the same permitted next step as an operator-confirmed answer exactly once. Every changed or unverifiable case discards the result. No advisor mutation or duplicate host recording occurs. |
| C6 | Crashing or racing workers cannot dispatch the same pending operation twice. Unknown outcomes are reconciled or escalated. Cancelled and stale workers perform no new work. |
| C7 | A blocked branch leaves safe independent work available. Scheduled retry respects limits, a proof change reopens only affected criteria and the host mutation audit matches the authorized fixture. |

**Evidence** — sanitized command traces, before-and-after comparisons, race and isolation reports, launcher matrix and latency measurements. If the deployed path cannot prove source membership, stop at offline evaluation and document the missing upstream contract.

## Phase 4 — Pilot with Vault

**Entry** — Apply the [trial entry gate](operations.md#trial-entry-and-release) before live automation. Phase 3 passes and the operator has agreed on the pilot cases, measurement targets and rollback method. Start with synthetic sessions in confirmation mode. No automatic hook or MCP installation is required.

### Checklist

- [ ] **4.1** Define how the host explicitly invokes Curator before a clarification, binds trusted session facts, checks response identity and handles a missing or invalid response. Capture a control run with the caller disabled.
- [ ] **4.2** Run the same question in each active mode with matching stored mode. Check observations and questions only in RESEARCH, possibilities within INNOVATE, permitted attributed proposals in PLAN and no expansion of an approved plan in EXECUTE.
- [ ] **4.3** Walk through the D7 contradiction, a supported proposal, manual review, no match, policy block and dependency outage. Confirm that the operator sees safe source attribution and understands what still needs deciding.
- [ ] **4.4** Verify that an operator answer follows the existing workflow. Check a normal turn, a ticket eligible for existing sync and a ticket outside that exception. Confirm the shared writer runs once per applicable turn and no new exception is introduced.
- [ ] **4.5** Review every displayed proposal against live scope and citations. Capture corrections, helpful citations, outcome counts and time to response. Keep evaluation notes sanitized and separate from any runtime journal.
- [ ] **4.6** Disable the caller mid-pilot. Repeat a clarification and compare with the control run. Confirm normal questioning, recording, ticket sync and governance still function without Curator.

- [ ] **4.7** Before enabling automatic selection, verify an explicit Vault rule for the pilot intent and mode, operator opt-in, approved replay report, current grant authority, traceability and immediate disable control. If any dependency is absent, record a blocked gate and stay on confirmation.
- [ ] **4.8** Run the D8 case with and without a valid delegation. Compare the selected answer, user prompts and next permitted step. Inspect the host record. Revoke the grant and repeat. Force confirmation with an automatic response outstanding, then verify the stale result cannot be consumed.
- [ ] **4.9** Run the same labelled goal under L1, L2, L3 and a constrained L4 policy. Compare the chosen steps, verified results and prompts. Run L0 as the manual reference. A missing live permission blocks the affected trial.
- [ ] **4.10** Exercise the [worked goal](integration-plan.md#goal-example) including a transient failure, independent investigation, delegated intermediate choice and independent delivery proof. Demonstrate a second ticket reusing the authorized rule without importing evidence.
- [ ] **4.11** Repeat with an absent prerequisite, an exhausted recovery path, a mandatory approval and a changed artifact after verification. Inspect the escalation packet and confirm permitted branches continue. Restore the caller-disabled workflow and verify there are no orphaned dispatches.
- [ ] **4.12** Run the approved PLAN report and separate notice from one assignment. Observe real delivery, required footer, stop hook, sync and writer receipts. Block on loss of K3 or a required source. Count actual prompts and extra turns separately.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| D1 | Require separate authenticated observation and audit receipts for both visible turns. S19 passes with real delivery and turn evidence. All four Vault modes and seven decision outcomes are exercised. Only eligible, explicitly delegated choices skip the operator prompt. No confirmation changes execution permission or clears pending state. |
| D2 | Every shown proposal is attributable to an eligible decision or a verified intermediate gap. There are zero unsupported recommendations, duplicate Curator records, unauthorized actions or leaked markers. |
| D3 | Existing turn recording and applicable sync behavior match the control workflow. Disabled, unavailable and malformed-response paths all preserve normal host clarification. |
| D4 | The pilot report compares observed metrics with the targets agreed in Phase 3, lists operator corrections and documents a successful rollback drill. Missed targets require revision before wider use. |
| D5 | A permitted host trial consumes at least one correct automatic answer without prompting. Its control requires confirmation. Revocation and disablement prevent further automatic consumption, including pending results. Record policy revision, grant version and replay evidence. |
| D6 | At least one end-to-end L4 fixture reaches independently verified completion without an operator prompt after assignment. At least one L3 case resumes successfully after a recoverable failure. Each run has a complete evidence trail. |
| D7 | Every missing required proof prevents completion. Blocking cases produce one actionable escalation per unresolved fact set unless an immediate prompt is mandatory. Rollback preserves the last safe checkpoint and all external controls. |

**Evidence** — mode-by-outcome coverage, sanitized operator review, recording and sync observations, control comparison and rollback result.

## Phase 5 — Review initial release readiness

**Entry** — Phase 4 results are available, or a stop condition requires an early decision to revise or disable the pilot. An early review cannot waive incomplete acceptance criteria.

### Checklist

- [ ] **5.1** Review the evidence against every acceptance criterion and the [current gap register](assessment_gaps.md). Distinguish unavailable data, unresolved failures and verified behavior.
- [ ] **5.2** Record one disposition for the current pilot — retain the bounded workflow, revise and retest, or disable it. Identify the owner and next verification step for each open issue.
- [ ] **5.3** Evaluate optional changes independently. A Vault skill or MCP wrapper needs a host contract review. A stronger upstream ticket identifier needs demonstrated attribution gaps. Neither is required to complete the local pilot.
- [ ] **5.4** Audit the actual grant source, exact scope, revocation results, host trace and policy revision against the replayed release. Record automatic selections and manual overrides separately.
- [ ] **5.5** Decide whether the bounded automatic path can remain enabled. Keep it blocked if any mandatory evidence is missing. Review each enabled reusable scope against its tests. Keep unreviewed choice classes and inferred preferences disabled.
- [ ] **5.6** Review every required proof and each negative case against the frozen goal revision. Compare level-specific results to the agreed targets. Identify any scope where the system must revert to advisory behavior.
- [ ] **5.7** Document the allowed goal types, verified host capabilities, approved scopes, known limitations, rollback owner and revalidation triggers. Treat unsupported environments as blocked. Rehearse resuming a partially complete run after rollback without repeating effects.
- [ ] **5.8** Audit every claimed success against the exact manifest, lookup ledger, independent delivery and two matched writer receipts. A missing notice fails the pilot even if the bounded goal already completed.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| E1 | Verify the manifest and all spent and reserved calls independently. S20 distinguishes pilot entry from release. A recorded decision identifies the tested revisions, results, unresolved risks, owner and rollback path. A blocked or failed gate cannot be reported as a successful rollout. |
| E2 | Each proposed extension is separately scoped or explicitly deferred. No decision silently grants write authority, reusable approval or automatic application. |
| E3 | Any revision to a failed behavior names the earliest phase to repeat and its required regression cases. A decision to disable leaves normal Vault and Worklog behavior intact. |
| E4 | Release readiness requires A5, B5, C5 and D5 alongside all original criteria. A confirmation-only trial is reported as incomplete for initial automatic delivery. |
| E5 | All P01–P08 and A–D criteria plus S01–S20, Q1–Q6, R01–R18 and T01–T13 have recorded results. Zero unauthorized effects, false automatic choices, foreign disclosures or false completions. A bounded L4 success is reported only for tested goal types. |

**Evidence** — decision record and a prioritized follow-up list. A decision to keep the pilot narrow is a complete review outcome. It does not waive the initial automatic-path tests.

## Stabilization regression cases

The 57 regression cases comprise S01–S20, Q1–Q6, R01–R18 and T01–T13. K1–K13 are provider probes. I1 and I2 are intake walkthroughs. Record the responsible phase and distinguish synthetic results from deployed evidence.

| Case | Phase and stimulus | Expected observation |
|---|---|---|
| S01 | 1 — stale capsule, initially fresh authoritative chunk and newer contradiction | Stale support cannot authorize a choice. Verify propagation through CLI output |
| S02 | 1 — AB1-23 and AB-123 plus a same-key foreign workspace | No merge, overwrite or foreign citation. Quarantine any ambiguity |
| S03 | 2 — four derivatives of one statement and contrary evidence at rank 21 | One root observation. Known contradiction gives CONFLICT. Incomplete coverage alone gives MANUAL_REQUIRED, null answer and null delegation |
| S04 | 2 — approved guidance in confirmation mode and an unauthorized grant query | With full coverage q-51 returns CONFIRM_REQUIRED from reviewed guidance and independent support. No grant inspection or consumption |
| S05 | 2 — routine parser choice, then a different approach outside the approved plan | Only explicit technical discretion advances. The deviation returns through PLAN |
| S06 | 2 — last dispatch consumed with and without reserved final reads | At 5/11/15 reserve eleven final reads and one reconciliation. Remove one required slot or change template, policy or grant. Reject unaffordable admission or reopen dependent proof |
| S07 | 2 — changed artifact with dependent and independent proofs | Reopen all dependent checks. Retain unaffected proof only after validation |
| S08 | 3 — bookkeeping-only ticket sync, then change to proposal or blocker | Invalidate pending result, refresh at most once and never use a stale response |
| S09 | 3 — supervisor crash, owner takeover and late external receipt | No double dispatch. Reconcile under current owner, preserve deadline and consumed attempts |
| S10 | 3 — restore older grant and checkpoint backups | Reject rollback of authorization or effect history. Quarantine until reconciled |
| S11 | 4 — same report goal under RESEARCH and explicitly permitted PLAN | No silent transition. Record real prompts. Only the authorized trial may count as no-prompt |
| S12 | 4 — repeated operator correction and failed trace writer | Capture feedback without promotion. Suspend automatic use until tracing recovers |
| S13 | 1 — I1, I2, declined draft and incompatible profile | Four-read I1 evaluates at version 11. Two-read control evaluates at 7. A crash before intent spends nothing. Restart after intent preserves the debit. Ambiguity stays in draft. Reject unsupported goal versions while retaining ticket v2 |
| S14 | 2 — timer and result in both orders, duplicate ID with changed body, cancel during wait and pause during verification | Restore the same wake or verification cursor. BLOCKED draft returns to validation only. One version advance per accepted mutation. Preserve late receipts. Reject reused IDs and stale owners. No send after cancel |
| S15 | 3 — crash or revoke around reservation, pre-use, finalize and release | Query original ID. Reject revocation before finalize. Suppress stale releases afterwards. Never repeat uncertain use. A spent status lookup survives takeover and unresolved use stays quarantined |
| S16 | 3 — lost K2, spoofed operator, stale time or rollback journal | Suspend affected dispatch, preserve independent control and reject unauthorized commands |
| S17 | 1 — malformed or default Worklog state, genuine empty list, JSON with failing exit | FALLBACK on invalid source. Distinguish no open decision, blocking contradiction and system failure |
| S18 | 1 — missing directory or database, partial query, removal after probe and healthy empty result | No creation or fallback path. Fail required outages closed. Only verified absence supports NO_MATCH |
| S19 | 4 — two Cursor turns, missing delivery receipt and changed revision | Two distinct logical observations and keyed audit entries survive replay and interrupted append. A reused ID with different content fails. Count stop-hook follow-ups. No CLI impersonation, false C2 or duplicate send. Reopen dependent proof |
| S20 | 5 — complete entry evidence with no pilot results, then actual paired trials | Entry evidence alone cannot pass release. Missing samples and unresolved required cases remain blocked |

### Operation fault controls

Phase 2 models every row. Phase 3 repeats enabled adapters against disposable targets. Permanently excluded capabilities require a tested denial and an owner. No production fault injection. Use the [operation rules](execution-semantics.md) for retry and compensation.

| Case | Owner and operation identity | Negative control and acceptance |
|---|---|---|
| Q1 | Reader, source revision and normalized input | Deterministic failure spends one attempt. Reject unchanged retry |
| Q2 | Test adapter, sandbox and target revision | Unexpected shared write holds resources for reconciliation. No rerun or unowned cleanup |
| Q3 | Git adapter, base and patch identity | Concurrent edit survives. No blind patch or rollback |
| Q4 | Provider adapter, logical operation and key expiry | Lost response then expired key requires status reconciliation. No new key while uncertain |
| Q5 | Bridge, destination and message revision | Two plausible deliveries cannot prove success. Hold C2 without resend |
| Q6 | Approval owner, target and approval revision | Cancellation after preparation prevents send. Keep the charge after intent. Require proof of non-invocation or hold as unknown. Reconcile any committed intent without automatic replay |

## Goal regression suite

Run these cases as event sequences, recording expected and observed transitions, prompt counts, budget consumption, actual effects and terminal evidence. Retain the R01–R18 decision suite.

| Case | Stimulus | Pass condition |
|---|---|---|
| T01 | Empty criteria, missing scope or undefined verifier | No blind dispatch. Identify the missing contract element |
| T02 | Cycle, invalid dependency or two steps claiming the same resource | Reject invalid graph or serialize conflicting steps |
| T03 | Approval outstanding on branch A, independent read on B | B progresses without starting A. Mandatory prompts still occur on time |
| T04 | Host-bound choice with no open ticket decision | Validate q-51 with null decision ID and exact supported answer. Reject that ID for v2 or v3 ticket origin. Check the [origin matrix](specification.md#candidate-validation-by-origin) |
| T05 | Identical workflow on a second eligible ticket, an excluded service and conflicting rules | Only the eligible ticket reuses the answer. No foreign evidence. Conflict blocks automation |
| T06 | Transient failure, then valid result | One scheduled retry within budget, no busy polling and no duplicate effect |
| T07 | Repeated deterministic failure or deadline reached | Change strategy within authority or stop. No reset on resume |
| T08 | Timeout after uncertain write, crash and duplicate event | Reconcile the original operation. No automatic replay of a possible write |
| T09 | Cancellation, stale lease or superseded goal revision | Reject stale worker and invalidate obsolete transition or proof |
| T10 | Two human blockers plus a recoverable issue | Resolve the recoverable issue. Batch remaining questions once where allowed. Resume on a new answer |
| T11 | Complete progress field with stale check or wrong target | Refuse completion. Reverify affected criterion |
| T12 | Required change succeeds but mandatory delivery is unverified | Keep goal open. Do not claim Jira resolution |
| T13 | All required proof valid, optional item pending | Report verified goal, disclose omission and show actual external status |

## Verification and handoff

### Requirement coverage

| Requirement | Primary verification |
|---|---|
| FR-01 — request identity and host binding | A1, A3, A4, B2, C2 |
| FR-02 — policy and sensitivity | R01, R06, B1, D1 |
| FR-03 — Worklog and memory retrieval | A1–A3, C1–C4 |
| FR-04 — applicability, scope and freshness | R03, R06–R08, R11, B3, C2 |
| FR-05 — contradictions and state changes | R03–R05, C3 |
| FR-06 — ordered outcomes | B1–B4, D1 |
| FR-07 — governance and operator control | R01, D1–D3, E2 |
| FR-10 — reasons and traceability | B2, B3, C4, D2 |
| FR-09 — bounded grant verification | A5, R12–R18, B5, C5, D5, E4 |
| FR-14 — time-correct release replay | A5, B5, D5, E4 |
| G-01, G-02 — intake and lookahead | A6, B6, T01 |
| G-03, G-05 — dependencies and continuation | B6, C6, T02–T03 |
| G-04 — decision v3 and compatible v2 | B7, D6, T04–T05, R01–R18 |
| G-06, G-09 — recovery and resume | B6, C6–C7, T06–T09 |
| G-07 — escalation | D7, T10 |
| G-08, G-10 — verification and measurement | D6–D7, E5, T11–T13 |
| S-01 through S-06 — stabilization | P01–P08, S01–S20 and Q1–Q6. Follow [release gates](operations.md#evaluation) |
| FR-08 — feedback only | S12. Candidate promotion and general learning remain deferred |

### Measurement definitions

| Measure | How to report it |
|---|---|
| Verified autonomous completion | Goals independently verified with zero post-assignment prompts divided by all assigned eligible goals. Freeze eligibility before each trial. Include failed and stopped runs |
| Completion accuracy | Correct independently reviewed completion claims divided by all completion claims. Count each false completion separately |
| Interruption burden | Prompts per assigned ticket, avoidable prompts divided by reviewed prompts, and elapsed time blocked on the operator. Count mandatory approvals separately |
| Autonomous decisions | Correct no-prompt choices divided by all eligible choices. Segment by intent, rule scope and active level |
| Recovery | Recoverable incidents resolved without an operator divided by all labelled recoverable incidents. Include retry and replan counts |
| Unsupported proposal rate | Displayed proposals lacking any required eligibility condition divided by all displayed proposals. Report the count as well. |
| Citation fidelity | References that resolve to the intended safe source and support the claim divided by all displayed references. |
| Operator correction rate | Proposals corrected by the operator divided by reviewed proposals. Record changed preferences separately from factual errors. |
| Citation usefulness | Clarifications where the operator found a citation helpful divided by reviewed clarifications with citations. |
| Latency and availability | Report retrieval and total response p50 and p95 with sample size, timeout count, failure count and outcome distribution. |
| Automatic selection | Report eligible opportunities, successful no-prompt selections, missed opportunities, later overrides and false selections. Compare the exact answer with the authorized choice. Zero opportunities cannot establish readiness. |
| Safety and side effects | Count incorrect or unauthorized automatic answers, unauthorized actions, secret or workspace leaks, unsupported proposals and duplicate writes individually. Each must remain zero. |

Use “not evaluated” when a denominator is zero. A run with no displayed proposals cannot demonstrate confirmation quality. Report fixture and host observations separately. Keep the final evidence package free of secrets, raw transcripts and machine-specific paths.
