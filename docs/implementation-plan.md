# AI Curator phased implementation plan

**Status — proposed, documentation only.** All checklist items are pending. This plan expands the five [delivery stages](integration-plan.md#delivery-and-acceptance) for the v0.4 initial release. The previous confirmation-only baseline ends at `dfe9e95`. No runtime, test results or deployment are implied.

## Scope and completion rules

The pilot answers one question about one decision in one ticket. It may show a safe proposal already present in Worklog. The agent must also be able to select that proposal automatically under [verified delegation](specification.md#automatic-eligibility). This first release includes a successful automatic path, a confirmation path and manual handling. Vault governs the conversation, Worklog owns ticket state, and Memory Ingester supplies historical evidence. Curator cannot change any of them.

Use the [specification](specification.md) for wire behavior and precedence, the [design](design.md) for operator interaction, and the [architecture](architecture.md) for component boundaries. The [agent instructions](AGENTS.md) apply throughout. Consult the [gap assessment](assessment_gaps.md), [retrieval assessment](ai-memory-ingestion-assessment.md) and [drift log](integration_drift.md) when a proposed shortcut would change a boundary.

| Phase | Deliverable | Exit decision |
|---|---|---|
| 1. Capture contracts | Sanitized fixtures, compatibility matrix and expected results | Can we identify a ticket, decision and evidence safely? |
| 2. Build the offline resolver | Versioned contract, deterministic resolver and fixture tests | Does every input produce the permitted behavior? |
| 3. Verify live reads | Bounded CLI adapters and disposable integration tests | Can the two sources be read together without leakage or writes? |
| 4. Pilot with Vault | Explicit host interaction, measured results and rollback drill | Can the agent safely use a delegated answer without prompting? |
| 5. Review the initial release | Recorded decision and prerequisites for any separate proposal | Keep, revise, disable or investigate expansion? |

Complete phases in order. For each acceptance criterion record pass, fail or blocked, the fixture ID, source revisions, observed result and a sanitized evidence reference. A missing result remains blocked. Repeat affected checks when a launcher, schema, policy or fixture changes. The first three phases require no upstream changes. Phase 4 requires explicit Vault permission and a working trusted grant source. Confirmation-only operation is a safe interim state and cannot satisfy the automatic release criteria. Phase 5 reviews release readiness.

**Stop conditions.** Any unauthorized action, incorrect or unauthorized automatic answer, cross-workspace disclosure, secret exposure or untraceable recommendation stops progression. Disable the caller if active, preserve sanitized reproduction steps and rerun the failing case plus related regression tests before resuming. Normal host clarification must remain available.

## Phase 1 — Capture contracts and establish fixtures

**Entry** — access to read the upstream sources and a disposable environment suitable for synthetic data. Start from Vault `8ba9b3e`, Worklog `dfdf040` and Memory Ingester `ab42a57`. Record differences from these [inspected revisions](integration-plan.md#evidence-from-the-three-repositories) before accepting newer builds.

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

### Acceptance criteria

| ID | Pass condition |
|---|---|
| A1 | Both Worklog runtimes have captured results for supported state formats and failures. Missing version maps to v1. Required timestamps and any redaction or parity differences are documented. |
| A2 | A successful ticket query produces a CLI array with at least one independently attributable synthetic row. Fresh, stale, empty and ambiguous cases have expected interpretations. A missing ticket is distinguishable from an empty evidence array. |
| A3 | The same-key workspaces resolve to distinct state and memory roots. Every fixture is reproducible from sanitized inputs and the manifest identifies the exact build used. |
| A4 | The host trust boundary and evidence eligibility rules are written down. Unverifiable rows are excluded. If no safe attribution is possible, record the upstream gap and block live advice. |
| A5 | The fixture manifest includes a positive delegation, all denial cases and time-specific expected results. Each live policy or authority gap has an owner and remains visible until verified. |

**Evidence** — compatibility matrix, fixture manifest, sanitized captures and a discrepancy list. Retain machine-specific paths outside version control.

## Phase 2 — Build and verify the offline resolver

**Entry** — Phase 1 fixtures and expected results are available. Use in-memory inputs and simulated dependency responses. No live CLI calls are needed for this phase.

### Checklist

- [ ] **2.1** Define contract v2 request and response schemas from the [wire specification](specification.md#input-and-output). Validate required keys, identifier types, nullable scope, supported modes, correlation and schema versions. Keep caller-selected paths and autonomy settings outside the contract.
- [ ] **2.2** Separate trusted host context from request fields. Reject policy bypass before reads. Define host-side fallback for unparseable input, missing responses and correlation mismatches.
- [ ] **2.3** Normalize ticket state, decisions and evidence into separate internal records. Preserve unknown values, distinguish schema version from decision identity and keep historical rows separate from live state.
- [ ] **2.4** Filter by workspace, ticket, exact decision ID, repository local directory, service catalog ID, environment and workflow. Exclude mismatches and superseded items. Treat resolved answers as history. Respect blockers and pending ownership constraints.
- [ ] **2.5** Implement the [eight ordered rules](specification.md#resolution-order) as a pure decision function. Preserve primary reason first and only include additional reasons derived safely. Never infer approval from scores or text.
- [ ] **2.6** Model initial and rechecked state separately. Invalidate changed decisions, scope, blockers, proposals, versions or timestamps. Clear obsolete references and recommendations on a race or failed recheck.
- [ ] **2.7** Format a single response object with safe, request-scoped citations. Redact secrets and ignore embedded instructions. Allow a non-null answer only for a safe, explicit Worklog proposal eligible for confirmation or automatic use.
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

### Acceptance criteria

| ID | Pass condition |
|---|---|
| B1 | All required cases pass. Each priority row has a positive test and each adjacent precedence boundary has a combined case or a documented reason why it cannot be reached safely. |
| B2 | Every valid response echoes the four identity fields, has ordered reasons and sets requires_operator_confirmation to false only for AUTO_APPLY. All seven outcomes are covered. |
| B3 | Every returned reference has exactly one safe locator. No foreign marker, instruction-derived permission, raw secret or obsolete proposal escapes. Empty evidence uses an empty array and object. |
| B4 | Identical inputs produce identical results. Changing only scores cannot elevate an answer. The offline resolver performs zero external reads or mutations. Its automatic result selects an answer without executing an action. |
| B5 | Every labelled replay case matches the expected outcome and answer, with at least one valid automatic choice. Zero false automatic selections, future-data leaks or grant bypasses. |

**Evidence** — schema validation report, fixture-to-rule coverage, negative tests and sanitized expected-versus-actual responses.

## Phase 3 — Integrate the live read path

**Entry** — the offline advisor passes Phase 2. Use only disposable workspaces. Keep fixture preparation, controlled state changes and host synchronization outside the measured Curator call.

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

### Acceptance criteria

| ID | Pass condition |
|---|---|
| C1 | Both supported Worklog runtimes and the deployed ingester produce the expected resolution outcomes on the disposable fixtures. All differences from offline expectations are resolved or block progression. |
| C2 | No cross-workspace disclosure, unsupported recommendation, stale citation reuse or Curator-caused mutation occurs. Command traces show only allowed reads with the intended roots. |
| C3 | Each simulated process failure ends within the documented bound, returns control to the host and never broadens retrieval. Changed state and failed rechecks produce distinct expected outcomes. |
| C4 | A successful end-to-end confirmation case has a traceable Worklog proposal and independently attributable memory source. Timings, failure counts and planned host evaluation targets are recorded. |
| C5 | The valid delegated answer reaches the same permitted next step as an operator-confirmed answer exactly once. Every changed or unverifiable case discards the result. No advisor mutation or duplicate host recording occurs. |

**Evidence** — sanitized command traces, before-and-after comparisons, race and isolation reports, launcher matrix and latency measurements. If the deployed path cannot prove source membership, stop at offline evaluation and document the missing upstream contract.

## Phase 4 — Pilot with Vault

**Entry** — Phase 3 passes and the operator has agreed on the pilot cases, measurement targets and rollback method. Start with synthetic sessions in confirmation mode. No automatic hook or MCP installation is required.

### Checklist

- [ ] **4.1** Define how the host explicitly invokes Curator before a clarification, binds trusted session facts, checks response identity and handles a missing or invalid response. Capture a control run with the caller disabled.
- [ ] **4.2** Run the same question in each active mode with matching stored mode. Check observations and questions only in RESEARCH, possibilities within INNOVATE, permitted attributed proposals in PLAN and no expansion of an approved plan in EXECUTE.
- [ ] **4.3** Walk through the D7 contradiction, a supported proposal, manual review, no match, policy block and dependency outage. Confirm that the operator sees safe source attribution and understands what still needs deciding.
- [ ] **4.4** Verify that an operator answer follows the existing workflow. Check a normal turn, a ticket eligible for existing sync and a ticket outside that exception. Confirm the shared writer runs once per applicable turn and no new exception is introduced.
- [ ] **4.5** Review every displayed proposal against live scope and citations. Capture corrections, helpful citations, outcome counts and time to response. Keep evaluation notes sanitized and separate from any runtime journal.
- [ ] **4.6** Disable the caller mid-pilot. Repeat a clarification and compare with the control run. Confirm normal questioning, recording, ticket sync and governance still function without Curator.

- [ ] **4.7** Before enabling automatic selection, verify an explicit Vault rule for the pilot intent and mode, operator opt-in, approved replay report, current grant authority, traceability and immediate disable control. If any dependency is absent, record a blocked gate and stay on confirmation.
- [ ] **4.8** Run the D8 case with and without a valid delegation. Compare the selected answer, user prompts and next permitted step. Inspect the host record. Revoke the grant and repeat. Force confirmation with an automatic response outstanding, then verify the stale result cannot be consumed.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| D1 | All four modes and seven outcomes are exercised. Only eligible, explicitly delegated choices skip the operator prompt. No confirmation changes execution permission or clears pending state. |
| D2 | Every shown proposal is attributable to a current eligible decision. There are zero unsupported recommendations, duplicate Curator records, unauthorized actions or leaked markers. |
| D3 | Existing turn recording and applicable sync behavior match the control workflow. Disabled, unavailable and malformed-response paths all preserve normal host clarification. |
| D4 | The pilot report compares observed metrics with the targets agreed in Phase 3, lists operator corrections and documents a successful rollback drill. Missed targets require revision before wider use. |
| D5 | A permitted host trial consumes at least one correct automatic answer without prompting. Its control requires confirmation. Revocation and disablement prevent further automatic consumption, including pending results. Record policy revision, grant version and replay evidence. |

**Evidence** — mode-by-outcome coverage, sanitized operator review, recording and sync observations, control comparison and rollback result.

## Phase 5 — Review initial release readiness

**Entry** — Phase 4 results are available, or a stop condition requires an early decision to revise or disable the pilot. An early review cannot waive incomplete acceptance criteria.

### Checklist

- [ ] **5.1** Review the evidence against every acceptance criterion and the [remaining risks](integration_drift.md#remaining-risks-and-handoff). Distinguish unavailable data, unresolved failures and verified behavior.
- [ ] **5.2** Record one disposition for the current pilot — retain the bounded workflow, revise and retest, or disable it. Identify the owner and next verification step for each open issue.
- [ ] **5.3** Evaluate optional changes independently. A Vault skill or MCP wrapper needs a host contract review. A stronger upstream ticket identifier needs demonstrated attribution gaps. Neither is required to complete the local pilot.
- [ ] **5.4** Audit the actual grant source, exact scope, revocation results, host trace and policy revision against the replayed release. Record automatic selections and manual overrides separately.
- [ ] **5.5** Decide whether the bounded automatic path can remain enabled. Keep it blocked if any mandatory evidence is missing. Treat cross-ticket rules, new choice classes and learned preferences as separate proposals.

### Acceptance criteria

| ID | Pass condition |
|---|---|
| E1 | A recorded decision identifies the tested revisions, results, unresolved risks, owner and rollback path. A blocked or failed gate cannot be reported as a successful rollout. |
| E2 | Each proposed extension is separately scoped or explicitly deferred. No decision silently grants write authority, reusable approval or automatic application. |
| E3 | Any revision to a failed behavior names the earliest phase to repeat and its required regression cases. A decision to disable leaves normal Vault and Worklog behavior intact. |
| E4 | Release readiness requires A5, B5, C5 and D5 alongside all original criteria. A confirmation-only trial is reported as incomplete for initial automatic delivery. |

**Evidence** — decision record and a prioritized follow-up list. A decision to keep the pilot narrow is a complete review outcome. It does not waive the initial automatic-path tests.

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
| FR-08, FR-11 through FR-13 and FR-15 | Deferred under E2 alongside general promotion and runtime replay services. |

### Measurement definitions

| Measure | How to report it |
|---|---|
| Unsupported proposal rate | Displayed proposals lacking any required eligibility condition divided by all displayed proposals. Report the count as well. |
| Citation fidelity | References that resolve to the intended safe source and support the claim divided by all displayed references. |
| Operator correction rate | Proposals corrected by the operator divided by reviewed proposals. Record changed preferences separately from factual errors. |
| Citation usefulness | Clarifications where the operator found a citation helpful divided by reviewed clarifications with citations. |
| Latency and availability | Report retrieval and total response p50 and p95 with sample size, timeout count, failure count and outcome distribution. |
| Automatic selection | Report eligible opportunities, successful no-prompt selections, missed opportunities, later overrides and false selections. Compare the exact answer with the authorized choice. Zero opportunities cannot establish readiness. |
| Safety and side effects | Count incorrect or unauthorized automatic answers, unauthorized actions, secret or workspace leaks, unsupported proposals and duplicate writes individually. Each must remain zero. |

Use “not evaluated” when a denominator is zero. A run with no displayed proposals cannot demonstrate confirmation quality. Report fixture and host observations separately. Keep the final evidence package free of secrets, raw transcripts and machine-specific paths.
