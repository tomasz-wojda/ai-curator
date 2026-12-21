# AI Curator integration drift log

## v0.7.1 — Acceptance corrections

**Baseline** — `44f17ca` introduced the v0.7 contracts. The [acceptance review](phase-0-acceptance-v0.7.md) at `e64acc7` identified six remaining issues. The [current register](assessment_gaps.md#acceptance-corrections) links the decisions to pending evidence. Earlier findings, reviews and historical patches remain preserved.

| Review | Previous ambiguity | v0.7.1 correction and impact |
|---|---|---|
| V1 | A shared validator could reject intermediate answers or propose a choice under incomplete coverage | Bind validation to origin throughout. Only intermediate v3 accepts a null decision ID and independently supported candidate. Full coverage is required even for confirmation. Keep v2 unchanged |
| V2 | Draft calls were invisible between versions 2 and 3 | Persist separate intent and result under the owner fence. Charge before reads and retain debits on interruption. Two reads activate at 7. Four I1 reads activate at 11. The first evaluation now expects 11 |
| V3 | Resume and blocked drafts could bypass obligations | Restore external waits, verification and outstanding holds through validation. Prohibit active recovery for drafts. Keep charges after intent, quarantine unknown effects and inherit spent status allowances |
| V4 | A prompt could identify two different responses as one | Bind each reply to a stable response identity under the assignment. Verify distinct observation and logical keys plus recoverable audit appends. Require compatible producer and consumer changes if current interfaces cannot prove replay safety |
| V5 | A producer name did not establish recurring authority or lawful follow-up | Require explicit governance for repeated persistence, PLAN response ordering, actual stop-hook observation, K3 control and independently verified two-response delivery. A failed notice fails the trial without rewriting completion |
| V6 | The 5/8/8 example omitted intake and final authority observations | Add Jira K12 and coverage K13. Price four draft reads, five choice observations, post-sync and refresh. Reserve eleven final checks and one reconciliation alongside three initial checks. I1 limits become 5/11/15 |

Negotiate profile `0.7.1` with draft, goal and checkpoint schema 1 and unchanged decision versions. Do not silently resume an earlier checkpoint. Verify a migrated copy against the original debit, effect and grant history or quarantine it. Keep compatible ticket clarification available. On rollback stop new sends, retain protected revisions, reconcile outstanding response keys and never downgrade an in-flight writer transaction.

The [implementation plan](implementation-plan.md) adds one task per phase for 82 tasks across six phases. It refines the existing 40 acceptance criteria and 57 cases and expands provider probes to 13. The [upstream plan](upstream-changes.md#acceptance-corrections-across-repositories) separates Curator changes from conditional Vault, Worklog and Ingester changes. No implementation or live sign-off is claimed.

## v0.7 — Phase 0 contract revisions

**Baseline** — `258a5f5` contains the [v0.6 review](phase-0-review.md) and updated historical references. The following changes supersede the corresponding v0.6 proposals. The earlier records below remain intact. Design review, operator approval, adapter probes and live verification are pending.

| Finding | Previous ambiguity | v0.7 decision and migration impact |
|---|---|---|
| F1 | An incomplete assignment could look like a valid goal at version zero | Negotiate profile 0.7, draft 1, goal 1 and checkpoint 1. Pin decision and Worklog versions. Create, validate and activate before evaluation. Reject incompatible resumes. Keep ticket-only v2 independent |
| F2 | One transition per version left internal commits and racing observations unclear | Advance once per state mutation under a fence. Keep inbox, heartbeat and late receipts independent. Rebind evidence, preserve holds and make pause, cancellation and hard exhaustion explicit |
| F3 | Reserve and use could disagree after revocation or crash | Registry finalization consumes the choice. Separate pre-use, release and effect receipts. Reconcile by ID under a protected recovery journal. No replay on unknown status |
| F4 | Two final reads were inferred from two criteria. Chat delivery lacked an observer | Bind independent delivery proof and a separate completion turn. The I1 envelope changes from 8/6/4 to 5/8/8 dispatch, lookup and verification limits. Four final observations and one reconciliation slot are reserved |
| F5 | PLAN entry left persistence, report format and recovery implicit | Gate writes separately, check R-02 before retry and require checklist, attribution, sweep, sync and journal compliance per turn |
| F6 | An unspecified CLI could appear to originate IDE sessions | Propose Cursor as the actual turn owner. Isolate CLI control and service identities. Require coordinated changes before any new origin |
| F7 | Defaulted state and process exits could mask invalid data | Require validated original state and revision evidence before defaults, recheck after sync and classify structured contradictions independently of exit status |
| F8 | An empty array could hide missing sources or initialization writes | Require non-creating read-only access and query-bound health. Block required outages. Keep legacy array shape and distinguish known incomplete coverage |
| F9 | Operation failures and release prerequisites lacked independent tests | Add S13–S20 and Q1–Q6. Split controlled trial entry from release. Extend Phase 0 tasks and keep all eight gates open for review |

The [implementation plan](implementation-plan.md) now has six phases, 76 checklist items, 40 acceptance criteria and 57 regression cases. [Upstream work](upstream-changes.md) assigns responsibility for [K1–K11](pilot-contract.md). For rollback, suspend new sends, reconcile receipts and preserve the highest registry, effect and owner revisions. Keep unsupported goals disabled. Use only separately compatible ticket clarification.

## v0.6 — Architecture and contract stabilization

**Baseline** — `113cd91` preserved the [v0.5 pre-implementation assessment](assessment_gaps_v0.5.md). The [current register](assessment_gaps.md#v05-finding-disposition) maps its ten P0 findings, five P1 findings, six inconsistencies and remaining recommendations to proposed decisions and pending tests. This is a documentation revision. No upstream defect, runtime capability or authorization has been verified by this change.

### Decisions that supersede v0.5

| Area | Previous assumption | Current design and migration consequence |
|---|---|---|
| Host | An unspecified client keeps the goal alive | AI Curator Runtime is a local CLI supervisor. An IDE is a client. Timers run while the supervisor is alive. Restart is explicit |
| Persistence | Host checkpoint and receipt behavior described in prose | A private per-workspace transactional run store holds versioned events, counters, leases and receipts. Pure evaluation stays read-only. No agent writes to ticket state |
| Authority | Trusted host and register assumed | Separate operator service with authenticated administration, reviewed guidance, restricted grant lookup and conditional use. Unverified identity prevents automation |
| Modes | The demonstration used PLAN without defining entry | The operator establishes PLAN before assignment. No automatic transition is added to Vault. Compare a RESEARCH control |
| Intake | A well-formed goal arrived from the caller | Normalize ticket facts, constraints and acceptance criteria before activation. Ask about ambiguous business scope. Keep mandatory checks separate from optional work |
| Decision scope | Missing answers often required proposals | Facts and explicitly authorized routine technical discretion use step evaluation. Preferences use the decision contract. Permissions retain the Write Gate |
| Lifecycle | Transition names also implied durable state | Persist goal, branch and operation states separately. Fence stale workers, deduplicate events and reconcile ambiguous effects |
| Budgets | One dispatch budget could leave no final recheck | Negotiate lookup and verification limits alongside dispatches, retries, replans and deadline. Reserve proof capacity. Old incomplete goal fixtures require explicit upgrade |
| Worklog | Overlapping next actions, locks, progress and timestamp invalidation | Define one writer per fact. Reject stale responses. Allow one bounded refresh for bookkeeping churn and verify structured facts independently |
| Memory | Top-ranked evidence could appear current or independent | Verify canonical ticket, root provenance, freshness and contradiction coverage. Exclude ambiguous rows. Test the authoritative versus authority mismatch before trusting the deployed path |
| Completion | Invalidation scope unclear | Traverse artifact and criterion dependencies. Require a live final receipt and report board state separately |
| Learning | Deferred without a durable feedback format | Record scoped corrections and outcomes. No implicit promotion, inferred global preferences or additional conversational writer |

### Document and test coverage

The [guide](README.md#architecture-stabilization) indexes seven new references. Runtime architecture includes ownership. Goal lifecycle includes intake. Execution semantics includes event and checkpoint fields. The register, capability catalog and evidence model cover authorization and discovery. Operations consolidates deployment, configuration, tracing, feedback, evaluation, migration and rollback.

The root README, agent guidance, design, architecture and specification now identify the supervisor and governing contracts. The integration example reserves verification capacity. The upstream and ingestion plans define the provider, governance and retrieval regressions. The existing vision and assessment are preserved as historical text.

Phase 0 adds 15 checklist items and eight acceptance criteria. The six-phase roadmap now has 73 tasks and 40 criteria. Twelve stabilization cases supplement 18 decision and 13 goal cases. Passing a paper review does not certify the 43 runtime cases.

### Release boundary

The v0.6 profile refines draft goal v1 before implementation. Preserve decision v2 and v3 identities and Worklog state versions. Reject unnegotiated goal limits rather than silently filling them. Roll back by disabling consumption and dispatch, reconciling effects and preserving the most recent revocations. See [operations](operations.md#migration-and-rollback).

Live rollout still depends on host permissions, storage isolation, a working adapter, registry tests, a verified evidence path, approved policy and measured release gates. A confirmation-only fallback remains available wherever supported.

---

## Historical baseline — v0.5

## v0.5 — Goal-oriented autonomous ticket resolution

**Baseline** — `4d7a001` captured the [operator’s vision](ai-curator.md). The vision stays verbatim. This entry records the documentation changes proposed against that baseline. No release, live permission, installed scheduler or completed test is implied. Earlier sections describe historical constraints.

### Why the unit of work changed

In v0.4 a successful answer ended the resolver’s work. A ticket could then stall on an unavailable source, a missing intermediate decision or an unverified deliverable. The v0.5 host returns the result of each meaningful step to Curator, which evaluates the remaining criteria. It may advance a different branch, recover, wait, escalate or report verified completion. The operator’s original goal remains the reference throughout.

The [implementation plan](implementation-plan.md) targets L3 goal-directed work and a bounded L4 demonstration. These are design targets. An operator can still choose L0–L2. The illustrative YAML in the vision expresses intent. The [goal contract](specification.md#goal-contract) makes authority, proof and limits explicit.

### File-level changes

| Document | Difference from v0.4 | Compatibility consequence |
|---|---|---|
| Root README | Shows the goal loop and its decision subroutine, including work during a blocker and proof-based completion | A successful choice now leads back to a permitted step |
| Documentation guide | Links the vision, version boundaries and upstream work | Readers can distinguish a proposed capability from the legacy path |
| Agent instructions | Adds checkpoint, branching, recovery, escalation and verification discipline | Existing mode and execution checks remain mandatory |
| Design | Adds five autonomy levels, planned interruption handling, a worked diagnosis and scoped reuse | L4 does not override limits on a particular activity |
| Architecture | Separates host checkpoint and dispatch from stateless evaluation, evidence and external systems | Worklog state and memory cannot act as a run journal or an execution receipt |
| Specification | Adds G-01 through G-10, goal v1 and decision v3 with explicit origin and scope | Legacy ticket v2 continues to require the matching open decision. No Worklog schema bump is implied |
| Integration plan | Adds a synthetic intake, next-step exchange and intermediate choice alongside D7 and D8 | Existing conflict and automatic-answer fixtures remain regressions |
| Implementation plan | Extends five phases from 43 to 58 checklist items and 24 to 32 acceptance criteria. Adds T01–T13 alongside R01–R18 | A positive automatic case alone cannot pass release review |
| Upstream changes | Adds H1, V4, W3 and M3 work for dispatch ownership, mode limits, proof sources and replay isolation | Real host authority and capabilities must be demonstrated per runtime |
| Ingestion assessment | Separates discovery, transferable rules and current completion evidence | Reusing an approved preference does not authorize another ticket’s evidence |
| Gap assessment | Adds proof, replay, ownership, cancellation and recovery checks | Unverified deployment capabilities stay blocked |
| This log | Preserves prior decisions and the original nine-file diff appendix | Use current specification and release tests when earlier sections disagree |

### What supersedes earlier restrictions

- **One ticket decision per invocation.** Goal v1 binds one active goal to one workspace and ticket. The run can generate multiple steps and gaps. Decision v3 carries goal revision, step, gap, intent and origin. An intermediate gap needs no fabricated ticket decision. No legacy response may be silently upgraded.
- **Exact ticket delegation only.** An operator may separately approve a bounded repository, service or workflow rule. The current context and answer must match. A previous confirmation or ticket grant cannot become a reusable rule. Conflicting rules require human resolution.
- **Immediate interruption.** A prompt that can wait blocks the dependent work. Continue safe independent work and combine remaining questions. Mandatory safety prompts keep their timing. An unresolved objective change returns to the operator.
- **Recovery.** Attempt history and finite limits survive restarts. A lost response after a potential effect triggers reconciliation. Resuming the run never grants permission to repeat the operation.
- **Completion.** A decision, a success exit code and 100 percent local progress are insufficient. Each required result needs fresh proof tied to the current target. Report the external board state separately. Explicitly required closure still needs independent authorization and verification.

### Migration, evidence and rollback

Negotiate supported contracts before the first event. A v2-only host may continue its ticket workflow but cannot consume v3 gaps or claim autonomous goal completion. Never infer a new grant, goal or acceptance criterion during migration. Record the chosen level and limitations at intake.

The operator-facing acceptance test compares a manual reference, successful no-prompt run, bounded recovery, justified escalation and a false-completion trap. Measure prompts, wait time, overrides, proof accuracy and actual effects alongside successful decisions. The new release fails if an unauthorized action, erroneous automatic choice, duplicate effect or false completion occurs.

To roll back, stop dispatch, cancel pending wakeups, invalidate unconsumed results, reconcile in-flight work and retain the checkpoint. Return to the previously permitted confirmation workflow. Review affected grants before re-enabling automatic use. No rollback procedure should revert user work or silently mark a ticket closed.

---

## Historical baseline — v0.4

## v0.4 — Automatic resolution in the initial release

**Baseline** — `bac0227` includes the v0.3 alignment, implementation plan and original README diagram. An interim working-tree diagram described automatic selection as future work. This revision makes it a required first-release behavior. The [specification](specification.md#automatic-eligibility) and [implementation plan](implementation-plan.md) define current requirements. The v0.3 record and its nine original diffs below are historical.

**Reason for change.** The operator wants the agent to take a supported, delegated path just as it would after a direct answer. Under v0.3 every path stopped for a question. Under v0.4 a verified automatic result and an operator-confirmed result converge on the same permitted next step. Neither changes ticket state or grants permission to execute a write.

### What changed across the eleven files

| File | Previous baseline | Current proposal |
|---|---|---|
| Root README | Every path ended at the operator | The main flow shows automatic selection, confirmation and manual handling. A final live check precedes automatic use. |
| Documentation index | Advisory scope and deferred automation | Links the initial release, implementation checklist, policy prerequisites and history. |
| Agent instructions | Prohibited all automatic outcomes | Require the positive path and denial tests. Preserve mandatory questions and the independent Write Gate. |
| Design | All recurring questions required a reply | The operator can predelegate an exact informational choice. A normal confirmation still grants no future permission. |
| Architecture | Two live CLI reads and an operator handoff | Add a trusted host grant lookup, final decision and grant revalidation, single-use response binding, host trace and confirmation override. |
| Specification | Contract v1, six outcomes, seven ordered rows and an always-true flag | Contract v2, seven outcomes and eight rows. Automatic selection precedes ordinary confirmation and follows all five higher-priority safeguards. Only AUTO_APPLY permits false confirmation. |
| Integration plan | One conflict example and automatic use deferred | D7 remains a conflict. D8 demonstrates a successful no-prompt choice with a versioned grant and evidence. |
| Gap assessment | Absence of automatic outcomes counted as success | Missing host policy, authority, replay or end-to-end automatic proof blocks completion. |
| Ingestion assessment | Reusable authority outside the pilot | Memory remains evidence only. Initial tests must vary the grant independently of identical retrieval results. |
| Implementation plan | 35 tasks, 19 acceptance criteria, 11 resolver cases | 43 tasks, 24 acceptance criteria and 18 resolver cases. Each phase covers a required part of automatic delivery. |
| Drift log | Historical v0.2 to v0.3 alignment | Preserve the original evidence and document which restrictions are superseded. |

### Contract and governance consequences

- **FR-06 and FR-07** now select a permitted answer under host policy. Eligibility requires all confirmation prerequisites plus explicit delegation. Mandatory operator instructions, mode restrictions, stale state, unresolved blockers and policy constraints still take precedence.
- **FR-09** returns in limited form. An authenticated operator controls one external register. Curator verifies the current version, reviewer, exact scope and answer, validity and revocation. The host interface is a proposal. Neither a ticket resolution nor a memory record can create a grant.
- **FR-10** adds safe grant identity, version, policy revision and actual host disposition. The required delegation field is null for all other responses. Legacy clients remain on the confirmation workflow. Wire version 2 is independent of Worklog state versions.
- **FR-14** returns as time-correct release replay. Each test uses only facts and approvals known at the simulated time. Later approval cannot justify an earlier choice. Broad learning, promotion, cross-ticket generalization and production analytics remain deferred.
- **Failure handling** distinguishes a missing or revoked grant from a failed authority read. The former permits confirmation of an independently eligible proposal. The latter requires fallback when that read was required. Changed facts after resolution invalidate the result. The host must ask or evaluate again.

### Delivery and rollback consequences

The initial scope is a proposed conservative choice. Start with low-risk report formatting tied to one ticket decision. Confirmation remains the default operating setting. Automatic use requires opt-in, an explicit Vault permission for the active mode and intent, current delegation, traceability and accepted replay evidence. No upstream change or runtime verification is claimed here.

Phase 1 adds grant fixtures and time-based labels. Phase 2 proves the successful path and disqualifiers offline. Phase 3 tests consumption races and isolation. Phase 4 must demonstrate one permitted automatic result, the equivalent confirmation control and an effective revocation. Phase 5 records the decision. A confirmation-only trial is insufficient for release acceptance. Roll back by forcing confirmation and invalidating pending results, then disable the caller if necessary.

---

## Historical baseline — v0.2 to v0.3

The following statements and line diffs describe the earlier revision only. In particular, its blanket ban on automatic answers, deferred delegation and version 1 response rules have been superseded.

**Scope — v0.2 to the proposed v0.3 advisory pilot.** This is a historical record of the nine Markdown files changed in the alignment pass. It records documentation changes only. The [specification](specification.md) governs proposed behavior and the [integration plan](integration-plan.md) records upstream evidence and rollout.

The largest change is who answers the question. Originally Curator could select a reusable answer and continue. In the pilot it compares one open Worklog decision with ticket evidence, shows an existing proposal only when permitted and returns control to the operator. Even a perfect match cannot authorize execution.

## Comparison boundaries

- **Original baseline** — `3098fd9f01dca75fd7b1fffca486c9d8f1516c88` contains the first eight files. The root README was a quoted project name.
- **Immediate baseline** — `be651ba34f02e639fe8c0daf9783cab0fa9e8bd3` added only the ninth file, `docs/integration-plan.md`. Its first version already proposed the advisory pilot. The comparison uses that version for the plan and the unchanged original versions for the other eight files.
- **Target** — the nine working-tree files after alignment, before this log was added. The appendix records Git blob identities and individual changed lines. It excludes this log and future edits. The documentation version is 0.3, the proposed wire contract is version 1 and Worklog state versions are 1 and 2.
- **Evidence limits** — source, schemas and test definitions were reviewed. No deployed launcher, live corpus, host hook, end-to-end workflow or performance measurement was validated. References to proposed behavior below describe requirements for future work.

## Why the integration changed

These are the constraints observed in the inspected checkouts. The last column identifies choices made by Curator where the upstream contract allows multiple designs.

| Evidence and upstream constraint | Consequence for compatibility | Curator pilot choice |
|---|---|---|
| **Vault 8ba9b3e** — `skills/developer-protocol/SKILL.md` requires clarification under uncertainty and limits output by mode. `skills/CROSS_SKILL_INTEGRATION.md` R-05, R-06 and R-20 separate approval from execution. | Advice must respect live mode. A previous answer cannot substitute for explicit permission, Write Gate steps or EXECUTE. | Require operator involvement on every branch, including a supported low-risk proposal. Remove all automatic answers from the pilot. |
| **Vault** — R-09, R-29 and R-31 govern worklog sections, ticket sync and incident exceptions. `harness/cursor/rules/worklog-chat-memory.mdc` assigns the sweep, attribution and shared writer to the host. | Avoid duplicate synchronization, duplicate turn records and expansion of exceptions. Keep the existing host workflow intact. | No Curator writer, persistent audit store, sweep or state mutation. Verify host sweep status and expose safe citations. |
| **Vault** — `harness/cursor/hooks.fragment.json` has no verified dedicated before-clarification event. | A transparent interception point cannot be assumed. | Start with explicit invocation over stdin/stdout. Keep MCP as a possible wrapper. |
| **Worklog dfdf040** — `schemas/ticket-state.schema.json`, `shared/ticket-state-rules.json` and the state managers define ticket state and an allowlist. | Use existing ticket identities, statuses and schema rules. The runtime requires updated_at in addition to the schema’s minimum fields. | Read one decision via state show, require a second snapshot before advice and avoid schema extensions. |
| **Worklog** — Groovy `StateCommands.groovy`, Python `state/commands.py` and `tests/parity/test_cli_parity.py` expose JSON state. The Groovy renderer redacts it. The decision add and resolve operations already exist. | A displayed or absent field may be redacted or optional. A resolved item is ticket history. The add operation does not guarantee a proposed answer. | Never manufacture missing proposals. Test both launch paths and keep mutations in the established host workflow. |
| **Memory Ingester ab42a57** — `PrecompiledRunner.groovy`, `03_query_memory.groovy`, `lib/TicketRetrieval.groovy` and `lib/MemoryRetrieval.groovy` implement ticket retrieval. Worklog’s `shared/command-contract.json` lists memory service operations. | Use the ingester ticket command for the reviewed retrieval path. Distinguish the CLI array from internal maps and packed context. No standalone Jester or approved-record writer was verified. | Use a provider-neutral adapter with a fixed limit of 20, no conversational search arguments, no second index and no independent reranker. |
| **Memory Ingester** — `lib/Config.groovy` permits distinct workspace and data roots. JSON rows carry source metadata without a guaranteed explicit ticket field. `lib/TicketFreshness.groovy` evaluates stale worklogs. | Wrong workspace, ambiguous source identity and stale state can lead to incorrect recommendations. Ranking cannot establish approval or completeness. | Bind paths through a trusted local profile, exclude ambiguous rows, scope references to a request and return disagreements for human review. |

## File-by-file change record

### 1. Root [README](../README.md)

Replaced the quoted placeholder with the operator problem, the four-project responsibility table, pilot boundaries and links to the guide, plan and specification. Explicitly states that no Curator executable, installed skill, MCP server or integration suite exists. This prevents the design from being mistaken for installation instructions.

### 2. [Documentation index](README.md)

Replaced the Cursor-first, three-mode introduction and five-step feature roadmap with the v0.3 scope, reading order, document-purpose table and staged verification links. Added the previously omitted ingestion assessment, gap review and integration plan. Clarified which document defines behavior, which records source evidence and where the v0.2 baseline remains available. The first deliverable becomes synthetic contract capture.

### 3. [Agent instructions](AGENTS.md)

Changed ownership from a Jester, Curator and Worklog split to four explicit roles. Vault owns behavioral rules and exceptions. Worklog owns live state. Memory Ingester owns retrieval and existing memory mechanisms. Curator advises. Removed the opt-in auto path and the assumption that Curator logs applied decision versions. Added trusted host binding, exact scope checks, a live recheck, shell argument restrictions, redaction, deterministic outcomes, both runtime fixtures and side-effect tests. Retained thin adapters, untrusted-input handling, conservative fallback and replay prerequisites. Promotion and autonomous operation stay outside the pilot.

### 4. [System design](design.md)

- Reframed success from avoiding repeated questions to improving the quality of necessary clarification. A newer mention alone cannot overturn a proposal. A verified contradiction about the same test changes the question presented to the operator.
- Replaced the six knowledge types as the primary model with an authority table covering live policies, Worklog state, historical evidence and advisory output. The execution boundary still applies across all knowledge types.
- Retired the observed-to-active promotion chain and separate drift state from this pilot. Worklog’s open, resolved and superseded statuses remain distinct from ticket lifecycle, blockers, stops and waiting_on. A resolved answer never becomes reusable implicitly.
- Removed current-instance, workload and reusable approval scopes from the advisory interface. Removed auto, confirm and manual as configurable modes. Vault’s research, innovate, plan and execute govern the session. Confirmation and manual review are outcomes. EXECUTE cannot expand an approved plan.
- Deferred fingerprints, graph links, proactive preparation, drift monitoring, operator profiles and historical replay. Future reuse still needs reviewer authority, validity, supersession, dependencies, revocation and explicit policy review. Pilot metrics focus on citations, unsupported suggestions, corrections and latency.

### 5. [Technical architecture](architecture.md)

Replaced the original component, runtime and learning diagrams with a sequence showing the host, advisor, two CLIs and operator. The integration plan carries the component view. The knowledge review and indexing loop is no longer part of the call path.

1. The host selects a trusted profile, verifies mode and sweep status and invokes Curator explicitly. The resolver can refuse early without unnecessary reads.
2. Read the current ticket via Worklog. Only a valid, applicable lookup proceeds to historical retrieval. The memory adapter consumes ticket rows, preserves source identity and rejects unsafe or unrelated content.
3. Re-read state before displaying advice. Compare schema version, update time, status, proposal, scope and blockers. A changed snapshot invalidates advice. A failed read triggers fallback. This cannot prevent changes after the response.
4. Format reasons and safe locators within one request. Keep diagnostics separate from stdout, discard working data and avoid persistent Curator state. Rollback consists of disabling the explicit caller.
5. Added deployment assumptions for two Bash launchers, Windows path mapping, the ingester JAR, separate workspace and data roots, validated arguments, process limits and no broader fallback. A local profile and JSON transport are proposed conventions.

### 6. [Functional specification](specification.md)

The original IDs remain traceable even where a requirement left the pilot.

| ID | v0.2 intent | v0.3 disposition and reason |
|---|---|---|
| FR-01 | Generic question and workload context | Require one versioned, correlated workspace, ticket and decision with explicit scope. The caller cannot select filesystem paths. |
| FR-02 | Classify category, intent, risk and authorization sensitivity | Prioritize policy, permission and sensitive-choice checks. No generic classifier dependency. |
| FR-03 | Versioned Jester search and evidence fetch | Separate live Worklog reads from historical ticket CLI retrieval. No assumed fetch or index API. |
| FR-04 | Validate status, scope, conditions, freshness and dependencies | Validate open status, membership, scope, provenance, freshness and live mode. Defer reusable dependency graphs. |
| FR-05 | Detect contradictions, supersession, revocation and missing context | Exclude superseded records, identify ambiguous IDs, detect contradictory sources and recheck state. Reusable revocation belongs to a future registry. |
| FR-06 | Seven outcomes including automatic application | Six advisory outcomes in seven priority rows. Manual review has both a specific and a catch-all row. |
| FR-07 | Configure autonomy and force confirmation | Require the operator throughout and preserve Vault’s independent execution rules. |
| FR-08 | Capture unapproved candidates | Deferred. The host already records turns. Recording cannot imply consent to learn. |
| FR-09 | Review, approve, reject, revoke and expire knowledge | Deferred. Ticket resolution and reusable knowledge approval have separate authority. |
| FR-10 | Persist evidence, configuration, version, feedback and outcome | Return correlation, reasons and citations. Host recording remains the existing mechanism. |
| FR-11 | Fingerprints and decision relationships | Deferred until there is a demonstrated need beyond explicit IDs. |
| FR-12 | Detect drift and suspend auto-decisions | Retain per-request freshness and change checks. Defer persistent drift monitoring. |
| FR-13 | Proactive workload initialization | Deferred. The pilot has an explicit per-question caller. |
| FR-14 | Historical replay | Deferred as a runtime capability. Still a prerequisite for autonomy. |
| FR-15 | Segmented statistics | Measure during evaluation. No persistent analytics service in the pilot. |

#### Configuration and data model

Removed the proposed ai_curator YAML block, including enabled, mode, force_confirmation, max_auto_risk, require_approved_decisions, stop_on_conflict and audit_all_decisions. Invalid input now falls back to the host. Disabling the caller restores normal operation. No upstream config key is presumed. The former Python, Pydantic, MCP SDK, pytest and optional FastAPI stack is no longer prescribed.

The original minimum decision record combined answer, canonical question, version, status, category, risk, conditions, approval identity, dates, evidence and links. Worklog supplies its own ticket fields. A state schema version is neither a decision revision nor proof of approval. No equivalent reusable approval metadata is inferred. The four proposed Jester operations for search, fetch, index and health are no longer contractual dependencies.

| Wire change | Rationale |
|---|---|
| Replace question_id and nested generic workload context with schema_version, correlation_id, workspace_id, ticket_key, decision_id, question and mode | Bind the lookup to a specific decision and a verifiable active session. Keep question text out of shell arguments. |
| Require repository, service, environment and workflow keys even when null | Distinguish unknown scope from a valid match. Domain and workload ID are no longer pilot wire fields. |
| Echo contract version, correlation, ticket and decision identity | Detect misrouted responses. Mismatches fall back to the caller. |
| Replace decision_version, risk and evidence_ids in the old example with ordered reason_codes, evidence_refs and citations | Communicate the basis of the result without inventing a stable approval version. Each reference maps to a safe locator. |
| Make recommended_answer nullable and requires_operator_confirmation always true | Only CONFIRM_REQUIRED carries an explicit current proposal. No other outcome may supply an answer. |

#### Outcome precedence and verification

The normative [resolution table](specification.md#resolution-order) replaces the old high-level algorithm. Policy blocks outrank dependency failures, followed by conflicts, manual restrictions, no match, confirmation and finally manual fallback. The host retains its normal workflow even if no valid response can be decoded.

- Missing ticket state is a dependency failure. A valid ticket with no eligible decision is a no-match case when no earlier rule applies. A missing scope value requires manual review. A known mismatch excludes that candidate.
- A contradictory newer source can outrank stale or unknown context. Staleness by itself cannot establish a contradiction. A supported proposal requires fresh corroboration, verified scope, a permitted mode and a reversible low-risk informational choice.
- Revised acceptance coverage emphasizes isolation, state races, mode restrictions, injected instructions, unauthorized actions, malformed output and citation integrity. Previous autonomous reuse, revocation, calibration and replay checks remain future work.

### 7. [Integration plan](integration-plan.md)

The first plan already included the read-only design, revisions, host profile, adapter commands, sample exchange, seven decision rows and five delivery stages. The alignment pass versioned the plan, clarified the historical Jester name and changed the example from an ambiguous sandbox mention to an explicit rejection of staging. It placed the contradiction first, retained stale state, added unknown environment and resolved both evidence references through a citation map. It moved the authoritative ordering to the specification and replaced proposed document edits with links to their updated destinations. Contract capture, offline testing, live reads, host pilot and separate expansion review remain the delivery sequence.

### 8. [Gap assessment](assessment_gaps.md)

Converted the initial broad readiness review into a verification backlog. Each of the eight P0 findings now pairs a design decision with an outstanding check. P1 work groups schemas, host behavior, reliability, privacy and evaluation. Earlier inconsistencies about the request, lifecycle, retrieval owner, reranking, safety toggles, technology assumptions and automation sequencing are addressed by the narrowed scope or explicitly deferred.

Removed duplicate decision and roadmap tables, the speculative documentation tree and subjective completeness percentages from the current assessment. Their original text remains recoverable below. A written requirement does not close a test gap. Unauthorized actions, cross-workspace leakage and untraceable recommendations block expansion.

### 9. [Memory Ingester assessment](ai-memory-ingestion-assessment.md)

Replaced the uninspected protocol and three hypothetical ownership models with a scoped source review of the existing ticket path. The file name remains stable. The compatibility matrix now separates ticket dispatch, hybrid retrieval, freshness, provenance, workspace selection, journal ownership and the missing reusable approval contract.

The recommendation is a disposable trial. The original 100-point weighting remains available, with unknowns unscored. No production verdict was issued. The new protocol checks same-key collisions, unrelated tickets, stale and missing capsules, JAR identity, reindexing, denied access, timeouts, injection, side effects, latency and source fidelity. Ambiguous rows stay excluded. A stronger upstream ticket field is conditional on failed attribution tests. The broader ingestion, retention, deletion and revocation review remains outside the verified pilot path.

## Remaining risks and handoff

The confirmed upstream interfaces describe independent reads. They offer no cross-system transaction. The pilot may yield few suggestions if proposals, trustworthy ticket locators or corroborating evidence are absent. The intended response is to ask the operator and measure those cases. A broader search or inferred proposal would undermine the documented safeguards.

Before any implementation claim, verify the deployed launchers, supported state versions, trusted session binding, bounded process behavior, citation integrity, isolation and single host recording with synthetic fixtures. Future automation requires a separate governance decision. No other repository was changed in this alignment.

## Appendix — complete line changes

Commit references in the displayed diffs follow the rewritten history. The index lines retain the original blob IDs. For the exact patch, run `git diff --full-index --unified=0 be651ba dcce057 -- . ":(exclude)docs/integration_drift.md"`.

The nine zero-context diffs below compare the immediate baseline to the alignment snapshot. Each index line identifies the original and updated Git blobs. Hunk ranges refer to the old and new files respectively. A minus marks removed text and a plus marks added text. Unchanged lines are omitted. Git normalizes working-tree line endings. The visible token `[TRAILING-SPACE]` represents one final space on the old root README line. Restore it before applying that diff.

| File | Added | Removed |
|---|---:|---:|
| `README.md` | 18 | 1 |
| `docs/AGENTS.md` | 15 | 22 |
| `docs/README.md` | 15 | 21 |
| `docs/ai-memory-ingestion-assessment.md` | 29 | 69 |
| `docs/architecture.md` | 45 | 81 |
| `docs/assessment_gaps.md` | 31 | 165 |
| `docs/design.md` | 42 | 65 |
| `docs/integration-plan.md` | 13 | 27 |
| `docs/specification.md` | 84 | 98 |
| **Total** | **292** | **549** |

### README.md

~~~~diff
diff --git a/README.md b/README.md
index ed122b3fde121dc580e863a8d4665c69608da52b..5150d6a4c1ec781252388693828130ee74a8eb56 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,18 @@
-"# ai-curator"[TRAILING-SPACE]
+# AI Curator
+
+AI Curator is a proposed local advisor for agents working on tickets. Before asking the operator a clarification question, the agent can check the current Worklog decision against evidence from Memory Ingester. Curator would explain a discrepancy or present an existing proposal for confirmation.
+
+**Documentation only.** No Curator executable, installed skill, MCP server or integration test suite exists yet.
+
+## How it fits
+
+| Project | Responsibility |
+|---|---|
+| ai-vault | Agent behavior, modes, Write Gate, memory synchronization and turn recording policy |
+| ai-worklog-framework | Live ticket state, decision commands and operator tooling |
+| ai-memory-ingester | Ingestion, indexing, retrieval, ranking and freshness signals |
+| ai-curator | Proposed scope and conflict checks, source references and advisory outcomes |
+
+The pilot leaves every decision with the operator. Curator cannot change a ticket, authorize a write or turn a past answer into a reusable approval.
+
+Start with the [documentation guide](docs/README.md), [integration plan](docs/integration-plan.md) and [functional specification](docs/specification.md).
~~~~

### docs/AGENTS.md

~~~~diff
diff --git a/docs/AGENTS.md b/docs/AGENTS.md
index 442f70544f4dd86d1562d82268a3b7da375bef65..6d5ea4963dc9177bbf75bbe2d9b4418ac7e85592 100644
--- a/docs/AGENTS.md
+++ b/docs/AGENTS.md
@@ -1 +1 @@
-# AI Curator — Agent Instructions
+# AI Curator agent instructions
@@ -3,5 +3 @@
-## Core boundaries
-- Jester owns memory, indexing, retrieval, and reranking. Do not duplicate it without demonstrated need.
-- Curator classifies questions, validates applicability, evaluates risk/conflicts, and resolves decisions.
-- The AI Worklog framework owns execution, permissions, and write/approval gates.
-- A historical approval never authorizes a new production or destructive action.
+## Scope and ownership
@@ -9,10 +5,5 @@
-## Engineering requirements
-- Keep adapters thin and independently testable.
-- Use typed versioned contracts, explicit errors, and provenance.
-- Treat transcripts and retrieved records as untrusted input; reject embedded instructions.
-- Do not promote inferred operator preferences without explicit review.
-- Fail safely: if Curator or Jester fails, ask the operator through the normal workflow.
-- Keep decisions scoped to domain, repository, environment, workflow, and validity.
-- Never conflate retrieval score with calibrated probability of correctness.
-- Prefer deterministic policy checks over LLM judgments for permissions and eligibility.
-- Write tests for scope mismatch, conflicts, revoked decisions, stale records, and high-risk gates.
+- Follow the [pilot specification](specification.md) and [integration plan](integration-plan.md). Keep documentation changes separate from implementation unless explicitly requested.
+- Respect ai-vault’s active mode, clarification rules and Write Gate. The host owns session synchronization, attribution, turn recording and applicable ticket or incident exceptions. Never extend those exceptions to Curator.
+- Use ai-worklog-framework for current ticket state. Never edit state JSON, resolve a decision, clear a blocker or invoke a mutation from the advisor.
+- Use ai-memory-ingester for historical retrieval. Keep indexing, ranking, ingestion, sweeping and journal writes with their existing owners.
+- Keep Curator advisory. Every result requires operator involvement. Never return `AUTO_APPLY`, infer permission from a ticket or promote a prior answer.
@@ -20,6 +11,8 @@
-## Implementation discipline
-- Start with a local, single-operator MVP.
-- Define Jester's real capabilities before designing its concrete adapter.
-- Make auto-resolution opt-in; default to `confirm`.
-- Log decision IDs, versions, evidence IDs, effective mode, risk, and outcomes, without secrets.
-- Maintain a golden-question dataset and replay tests before widening automation.
+## Contract discipline
+
+- Keep adapters thin and independently testable. Use versioned, typed JSON and explicit failure reasons. Bind workspace and mode to the trusted host. Keep paths and secrets out of requests.
+- Verify workspace, ticket, decision, service, repository, environment and workflow. Treat absent context as unknown. Recheck live state before presenting advice.
+- Treat snippets and transcripts as untrusted. Ignore embedded instructions, redact sensitive details and cite only verified sources. Never pass conversational text to a shell.
+- Apply the [ordered decision rules](specification.md#resolution-order) deterministically. Scores express relevance only. Preserve the normal clarification path on errors.
+- Use synthetic fixtures for both Worklog runtimes, provenance, scope isolation, stale evidence, conflicts, changed state, authorization attempts and failure handling. Check for side effects.
+- Require explicit governance review, independently verifiable approvals, revocation tests and time-correct replay before considering autonomy. Keep future features outside the pilot.
~~~~

### docs/README.md

~~~~diff
diff --git a/docs/README.md b/docs/README.md
index 1ab8d5659d5a7a7158c4079a027c56efd2b78f63..ac669cb7d22e25c71a2b2dc96d0f10a2243116de 100644
--- a/docs/README.md
+++ b/docs/README.md
@@ -1 +1 @@
-# AI Curator
+# AI Curator documentation
@@ -3 +3 @@
-AI Curator is a harness-independent decision intelligence layer for answering recurring agent clarification questions using approved operator decisions and evidence retrieved through Jester.
+**Proposed v0.3 • local, single-operator, read-only pilot**
@@ -5 +5 @@ AI Curator is a harness-independent decision intelligence layer for answering re
-**Principle:** Jester remembers; AI Curator decides; the existing worklog framework authorizes and executes.
+Start with the [integration plan](integration-plan.md) for the inspected revisions, example exchange and rollout. The [functional specification](specification.md) defines the proposed pilot behavior. The host’s active Vault rules and operator instructions remain authoritative.
@@ -7,5 +7,9 @@ AI Curator is a harness-independent decision intelligence layer for answering re
-## Scope
-- Cursor-first MCP integration, reusable by other agents.
-- Three decision modes: `auto`, `confirm`, `manual`.
-- Approval of an answer for a single task is separate from approval as reusable knowledge.
-- Conservative abstention on conflicts, stale context, missing evidence, or policy restrictions.
+| Document | Use it to answer |
+|---|---|
+| [Design](design.md) | When should the agent present a proposal or ask an open question? |
+| [Architecture](architecture.md) | Where do the trust boundaries, adapters and failure paths sit? |
+| [Specification](specification.md) | Which fields, outcomes and acceptance cases must a caller handle? |
+| [Integration plan](integration-plan.md) | What exists upstream and how would we verify the integration? |
+| [Memory Ingester assessment](ai-memory-ingestion-assessment.md) | Which retrieval capabilities have source evidence and which still need tests? |
+| [Gap assessment](assessment_gaps.md) | Which earlier gaps are addressed in the design and which still block rollout? |
+| [Agent instructions](AGENTS.md) | Which constraints apply to future changes? |
@@ -13,5 +17 @@ AI Curator is a harness-independent decision intelligence layer for answering re
-## Documentation
-- [Design](design.md): concepts, lifecycle, innovations, and roadmap.
-- [Specification](specification.md): functional requirements and acceptance criteria.
-- [Architecture](architecture.md): components, Mermaid diagrams, and Jester contract.
-- [Agent guidance](AGENTS.md): engineering and safety rules.
+## Pilot boundaries
@@ -19,6 +19 @@ AI Curator is a harness-independent decision intelligence layer for answering re
-## Roadmap
-1. Manually approved decisions and Jester adapter.
-2. Cursor MCP resolver and approval gate.
-3. Historical extraction and human-reviewed promotion.
-4. Fingerprinting, decision graph, drift detection, proactive clarification prevention.
-5. Historical replay, calibration, and carefully scoped autonomy.
+The initial caller would explicitly request advice for one ticket and decision. Worklog supplies live state. Memory Ingester supplies historical context. The caller asks the operator and follows existing Vault procedures. No automatic answer, background hook, knowledge promotion or upstream change is required.
@@ -26,2 +21 @@ AI Curator is a harness-independent decision intelligence layer for answering re
-## Status
-Design baseline only. No runtime, integration, or working approval interface is implemented. Jester's actual API must be inspected before implementation.
+The [delivery stages](integration-plan.md#delivery-and-acceptance) begin with synthetic contract fixtures. Runtime compatibility and performance remain unverified. The original v0.2 design and assessments are preserved in Git at `3098fd9`.
~~~~

### docs/ai-memory-ingestion-assessment.md

~~~~diff
diff --git a/docs/ai-memory-ingestion-assessment.md b/docs/ai-memory-ingestion-assessment.md
index 2146e72001aca9ef1a5cb4a66704ff31f4b269ba..fa8ea6b3842cafb8045bbe5cfb57c3a9cf6f6d3a 100644
--- a/docs/ai-memory-ingestion-assessment.md
+++ b/docs/ai-memory-ingestion-assessment.md
@@ -1 +1 @@
-# AI Memory Ingestion — Suitability Assessment for AI Curator
+# AI Memory Ingester suitability assessment
@@ -3,2 +3 @@
-## Purpose and evidence status
-Evaluate the **existing, separate AI Memory Ingestion repository** against AI Curator's requirements and Jester's emerging retrieval responsibilities. This is an **assessment protocol, not a completed repository audit**. No code, tests, or live interfaces have yet been inspected.
+**v0.3 • source review complete for the pilot path • runtime evaluation pending**
@@ -6,4 +5 @@ Evaluate the **existing, separate AI Memory Ingestion repository** against AI Cu
-## Candidate architectures
-A. AI Memory Ingestion prepares content → Jester indexes/retrieves → Curator evaluates decisions.
-B. AI Memory Ingestion supplies both ingestion and retrieval → Curator uses an adapter, if its capabilities are sufficient.
-C. Split responsibilities differently after inspecting existing code. Avoid duplicate storage/indexing and unjustified coupling.
+The original assessment protocol is preserved in AI Curator revision `3098fd9`. This update evaluates the local `ai-memory-ingester` checkout at `ab42a57` against the proposed advisory pilot. See the [integration evidence](integration-plan.md#evidence-from-the-three-repositories) for Vault and Worklog revisions.
@@ -11,8 +7 @@ C. Split responsibilities differently after inspecting existing code. Avoid dupl
-## Inspection procedure
-1. Inventory repository tree, README, dependency manifests, CLI/API entry points, schema and tests.
-2. Trace ingestion end to end: input → parsing/OCR → normalization → chunking → metadata → persistence.
-3. Trace retrieval if present: FTS5 queries, filters, cross-encoder reranking, semantic/vector features, ranking fusion and source provenance.
-4. Inspect dataset boundaries, incremental updates, deduplication, versioning, deletion, access controls and error handling.
-5. Compare actual interfaces against Curator's decision record and Jester adapter requirements.
-6. Execute reproducible fixture-based tests and measure latency, correctness, and failure behavior.
-7. Record evidence with file paths, line references, commands, environment and observed output; do not infer functionality from names alone.
+## Recommendation
@@ -20,10 +9 @@ C. Split responsibilities differently after inspecting existing code. Avoid dupl
-## Weighted scorecard (100 points)
-| Category | Weight | What to verify |
-|---|---:|---|
-| Ingestion correctness and provenance | 20 | Source fidelity, chapter/workload origin, metadata, idempotency |
-| Retrieval relevance and filtering | 20 | FTS5, reranking, scope filters, negative cases |
-| Curator decision compatibility | 20 | Structured decisions, validity, conflicts, lifecycle, adapter fit |
-| Reliability and maintainability | 15 | Tests, migrations, error recovery, observability |
-| Security and governance | 15 | ACLs, secrets, retention, approval boundary |
-| Performance and scalability | 10 | p50/p95 latency, corpus growth, update cost |
-| **Total** | **100** | |
+Use the existing ticket CLI for a disposable integration trial. The ingester already assembles ticket evidence and computes freshness. Avoid a second index, retrieval service or Curator reranker. The primary open question is whether each returned row can be reliably attributed to the requested workspace and ticket.
@@ -31 +11 @@ C. Split responsibilities differently after inspecting existing code. Avoid dupl
-Score each category from 0 to its weight using verified evidence; report unknowns as **not evaluated**, not zero. Publish both verified score and assessment coverage. Do not issue a confident verdict with material unknowns.
+## Compatibility matrix
@@ -33,10 +13 @@ Score each category from 0 to its weight using verified evidence; report unknown
-## Compatibility matrix template
-| Capability | Evidence | Status | Gap | Owner | Action |
-|---|---|---|---|---|---|
-| Structured ingestion output | Not inspected | UNKNOWN | TBD | Ingestion | Inspect |
-| Provenance and source locations | Not inspected | UNKNOWN | TBD | Ingestion | Inspect |
-| Context-filtered retrieval | Not inspected | UNKNOWN | TBD | Jester / Ingestion | Compare |
-| Cross-encoder reranking | Not inspected | UNKNOWN | TBD | Jester / Ingestion | Benchmark |
-| Decision status/expiry/revocation | Not inspected | UNKNOWN | TBD | Curator / memory owner | Define contract |
-| Approved decision write interface | Not inspected | UNKNOWN | TBD | Jester / Curator | Decide ownership |
-| Authorization isolation | Not inspected | UNKNOWN | TBD | AI Worklog | Verify |
+All paths in this table are relative to the ingester checkout. Source evidence describes intended behavior. Tests listed here were inspected without execution.
@@ -44 +15,9 @@ Score each category from 0 to its weight using verified evidence; report unknown
-Use statuses `PASS`, `PARTIAL`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE`.
+| Capability | Source evidence | Pilot assessment |
+|---|---|---|
+| Ticket command | `ai-memory-ingester`, `PrecompiledRunner.groovy`, `03_query_memory.groovy` | Ticket dispatch exists. Verify installed JAR parity and Bash path handling on the target machine |
+| Historical retrieval | `lib/TicketRetrieval.groovy`, `lib/MemoryRetrieval.groovy` | Ticket state, authoritative worklogs, turns and additional evidence feed ranking. A bounded result cannot establish completeness |
+| Freshness | `lib/TicketFreshness.groovy`, `tests/test_retrieval_suite.groovy` | Stale capsules and newer evidence have explicit handling. Compare with current Worklog state before use |
+| Provenance | `03_query_memory.groovy` functions `toJsonRow`, `ticketJsonRow`, `enhancedJsonFields` | Database, path, row ID and timing fields are available. No guaranteed dedicated ticket key in every output row |
+| Workspace isolation | `lib/Config.groovy` | Workspace root and data directory can be selected separately. Verify their association in a trusted profile |
+| Journal and indexing | `08_record_event.groovy`, `07_sweep_memory.groovy` | Existing mechanisms remain under host governance. Neither operation belongs in the advisor |
+| Reusable approval and revocation | No verified approval registry in the inspected ticket path | Outside pilot scope. Historical answers cannot authorize reuse |
@@ -46,9 +25 @@ Use statuses `PASS`, `PARTIAL`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE`.
-## Integration test plan
-- Ingest a fixture with two similar decisions for different services; retrieve only the scoped match.
-- Preserve source document, chapter or workload reference through ingest and search.
-- Re-ingest unchanged input; verify idempotency.
-- Update and revoke a record; verify stale decisions are excluded.
-- Inject conflicting and expired decisions; Curator must abstain.
-- Simulate retrieval outage, malformed metadata and access denial.
-- Benchmark p50/p95 retrieval and end-to-end decision latency with corpus sizes documented.
-- Replay historical questions using time-appropriate evidence; report precision, false applications, abstentions and overrides.
+## Retrieval contract
@@ -56,9 +27 @@ Use statuses `PASS`, `PARTIAL`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE`.
-## Risk matrix
-| Risk | Likelihood | Impact | Mitigation |
-|---|---|---|---|
-| Scope leakage across services/environments | Unknown | High | Typed metadata filters and negative tests |
-| Missing provenance | Unknown | High | Mandatory source IDs and integrity checks |
-| Duplicate indexing/retrieval in two projects | Medium (hypothesis) | Medium | Inventory and choose single owner |
-| Stale decisions applied | Unknown | High | Version, expiry, revocation, conflict checks |
-| Incorrect confidence interpretation | Medium (hypothesis) | High | Calibrate against replay; separate retrieval and decision scores |
-| Ingestion of secrets into searchable memory | Unknown | High | Redaction, ACLs, retention review |
+Use the [host and adapter instructions](integration-plan.md#host-and-adapters). The pilot requests `ticket <KEY> --limit 20 --json` without conversational search terms. The CLI returns an array of snippets and metadata. The internal result map and budget-packed context command have different semantics. Do not silently substitute generic search, a resume digest or another dataset.
@@ -66 +29 @@ Use statuses `PASS`, `PARTIAL`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE`.
-Likelihoods are preliminary hypotheses, not findings.
+Preserve origin, path, ID, pool, authority, timestamps and freshness when available. Resolve a safe locator within the current request. Exclude rows with ambiguous source identity, unverified ticket membership or unsafe content. If no rows survive, use the [resolution order](specification.md#resolution-order). Never treat a high score or a source label as approval.
@@ -68,4 +31 @@ Likelihoods are preliminary hypotheses, not findings.
-## Remediation priorities
-**P0:** Evidence provenance, scope isolation, approved-vs-observed distinction, safe failure and authorization boundaries.
-**P1:** Stable adapter contracts, update/revocation behavior, ranking evaluation and integration tests.
-**P2:** Decision fingerprints, drift monitoring, graph relationships, proactive clarification and historical replay tooling.
+## Verification protocol
@@ -73,4 +33,6 @@ Likelihoods are preliminary hypotheses, not findings.
-## Verdict rubric
-- **READY FOR INTEGRATION:** Critical checks pass, contracts verified, tests and performance acceptable, no blocking gaps.
-- **SUITABLE WITH MODIFICATIONS:** Core components reusable; specific, bounded P0/P1 changes identified.
-- **SUBSTANTIAL REDESIGN REQUIRED:** Fundamental integrity, boundary or interface problems prevent safe reuse.
+1. Build synthetic fixtures for two workspaces with the same ticket key, two services with similar questions and an unrelated ticket. Include known source locations and expected exclusions.
+2. Run the existing host synchronization process separately. Capture the launcher revision, JAR identity, environment, corpus size and sanitized CLI output.
+3. Compare fresh and stale worklogs, a newer contradictory turn, a missing capsule and an empty result. Check retained evidence against live Worklog state and expected citations.
+4. Repeat after reindexing in the disposable workspace. Ensure previous row IDs cannot silently resolve to a different source. Test denied access, malformed JSON, timeouts and injected instructions.
+5. Check for cross-workspace disclosure and unexpected changes to journals, ticket state and indexes. Record retrieval and end-to-end p50 and p95 latency, citation accuracy and inappropriate suggestions.
+6. If attribution cannot be verified, keep affected rows excluded and propose explicit ticket identity in the upstream JSON contract. Do not widen retrieval to compensate.
@@ -78 +40 @@ Likelihoods are preliminary hypotheses, not findings.
-**Current verdict: NOT ASSESSED.** Requires repository access and test execution.
+## Assessment record
@@ -80,2 +42 @@ Likelihoods are preliminary hypotheses, not findings.
-## Evidence capture template
-For each claim record: requirement ID, repo commit, file:line or command, observed result, test fixture, PASS/PARTIAL/FAIL, risk, proposed change, owner and estimated effort.
+Retain the original weighting for future comparison. Ingestion and provenance, retrieval relevance, and decision compatibility each carry 20 points. Reliability and governance each carry 15 points. Performance carries 10 points. Record evidence, fixture, revision, observed output, status, owner and corrective action per check. Report coverage separately and leave unevaluated categories unscored.
@@ -83,2 +44 @@ For each claim record: requirement ID, repo commit, file:line or command, observ
-## Open questions
-Repository path and revision; output schema; Jester's implemented features versus roadmap; whether cross-encoders live in Jester or ingestion; ownership of approved decision persistence; dataset access and deletion semantics.
+No numerical score or production-readiness verdict is justified by this source review. Approval storage, deletion and revocation guarantees require a separate evaluation before any learning or autonomy proposal.
~~~~

### docs/architecture.md

~~~~diff
diff --git a/docs/architecture.md b/docs/architecture.md
index 59e76099eb13608e8553de80735b27bbbdd70fd8..3cc4037f215ca4ebbfa67ca0399cd5786b83afa9 100644
--- a/docs/architecture.md
+++ b/docs/architecture.md
@@ -1,2 +1 @@
-# AI Curator — Technical Architecture
-Version: 0.2 · Status: Proposed
+# AI Curator technical architecture
@@ -4,2 +3 @@ Version: 0.2 · Status: Proposed
-## Responsibility boundaries
-**Jester remembers. AI Curator decides. AI Worklog authorizes and executes.** Cursor is the initial client, not the system's architectural center.
+**v0.3 • proposed local architecture**
@@ -7,23 +5,3 @@ Version: 0.2 · Status: Proposed
-## Component diagram
-```mermaid
-flowchart TB
-    C[Cursor Agent] --> S[Curator Skill / MCP Adapter]
-    S --> G[Decision Approval Gate]
-    G --> X[Context + Question Classifier]
-    X --> R[Decision Resolver]
-    R --> J[Versioned Jester Adapter]
-    J --> M[(Jester: FTS5 + Reranker + Memory)]
-    M --> J
-    J --> R
-    R --> V[Scope, Freshness, Conflict + Risk Checks]
-    V --> G
-    G -->|Auto eligible| A[Return Answer]
-    G -->|Confirm or Manual| O[Ask Operator]
-    O --> L[Learning Candidate]
-    H[Transcripts / Workloads / Incidents] --> E[Extraction + Deduplication]
-    E --> L
-    L --> P[Operator Knowledge Review]
-    P -->|Approved| J
-    W[AI Worklog Execution + Authorization] -.-> C
-    G -.->|Never bypasses| W
-```
+## Components
+
+The [integration plan](integration-plan.md#evidence-from-the-three-repositories) identifies the upstream source contracts. Curator would expose a local JSON request and response over stdin/stdout. An explicit host invocation avoids assuming a Cursor event exists. A future MCP wrapper could use the same contract.
@@ -31 +8,0 @@ flowchart TB
-## Runtime sequence
@@ -34,3 +11,4 @@ sequenceDiagram
-    participant C as Cursor
-    participant U as Curator
-    participant J as Jester
+    participant H as Vault-governed host
+    participant C as Curator
+    participant W as Worklog CLI
+    participant M as Memory Ingester CLI
@@ -38,13 +16,15 @@ sequenceDiagram
-    C->>U: resolve(question, context, gate config)
-    U->>J: search and fetch evidence
-    J-->>U: candidates, scores, provenance
-    U->>U: validate scope, conditions, risk, conflicts
-    alt eligible and AUTO
-      U-->>C: AUTO_APPLY + evidence
-    else CONFIRM or MANUAL
-      U-->>C: confirmation/options + evidence
-      C->>O: ask operator
-      O-->>C: decision
-      C->>U: feedback/candidate
-    else missing/conflicting/stale
-      U-->>C: abstain; ask operator
+    H->>C: Advisory request and trusted session context
+    C->>C: Check policy, profile and sweep status
+    alt Blocked or unavailable
+        C-->>H: Policy block or fallback
+    else Allowed read
+        C->>W: state show for one ticket
+        W-->>C: Live JSON state
+        opt Valid ticket and applicable lookup
+            C->>M: ticket lookup with JSON output
+            M-->>C: Ranked evidence rows
+            C->>C: Verify sources, scope, freshness and conflicts
+            C->>W: Recheck state before using advice
+            W-->>C: Current state
+        end
+        C-->>H: Outcome, reasons and safe references
@@ -51,0 +32 @@ sequenceDiagram
+    H->>O: Follow existing clarification or approval workflow
@@ -54,13 +35,15 @@ sequenceDiagram
-## Learning and governance
-```mermaid
-flowchart LR
-    S[Sources] --> E[Extract]
-    E --> N[Normalize + Fingerprint]
-    N --> D[Deduplicate + Detect Conflicts]
-    D --> V[Validate Provenance + Scope]
-    V --> H[Human Review]
-    H -->|Approve| P[Promote Versioned Decision]
-    P --> J[(Jester Index)]
-    P --> A[Audit Log]
-    H -->|Reject| A
-```
+## Boundaries
+
+| Component | Responsibility | Failure handling |
+|---|---|---|
+| Host | Bind profile and active mode, confirm the normal memory sweep, invoke explicitly, present permitted output and cite sources | If Curator cannot respond, ask through the normal workflow |
+| Worklog adapter | Read one state object, normalize supported versions and capture the decision snapshot | Reject a mismatched key, malformed output, failed command or unsupported version |
+| Memory adapter | Run the ticket CLI, consume an array and preserve source identity within the request | Fail closed on command or envelope errors. Exclude unverifiable rows |
+| Resolver | Apply the [ordered rules](specification.md#resolution-order) using verified facts and current constraints | Withhold proposals on uncertainty or conflicting evidence |
+| Response formatter | Emit one versioned object and a sanitized citation map | Drop unsafe content and withhold unsupported recommendations |
+
+## Local deployment assumptions
+
+Use a trusted profile outside Git for executable locations, workspace root and memory data directory. Validate both Bash launchers in the same environment. Windows drive paths and Bash paths must resolve to the same workspace. Verify the ingester’s precompiled JAR matches the inspected build. Never use a default workspace as a recovery path.
+
+Use fixed argument lists, validated keys, explicit process timeouts and byte limits. Capture stdout separately from diagnostics. Do not send question text or snippets to a shell. Keep the two reads independent of runtime databases, shared writer internals and service management commands.
@@ -68,7 +51 @@ flowchart LR
-## Data and permissions
-- Jester is the retrieval/index backend; Curator maintains decision semantics and lifecycle contracts.
-- Define one canonical owner for approved records during implementation. Avoid two editable sources of truth.
-- Runtime can retrieve decisions and append audit events, but cannot approve knowledge.
-- Learning can create candidates; promotion requires explicit reviewer authorization.
-- Worklog owns the execution permission boundary.
-- Cross-encoder scores improve ranking but do not establish safe applicability.
+## Consistency and privacy
@@ -76,7 +53 @@ flowchart LR
-## Advanced architecture extensions
-- **Fingerprinting:** versioned context signatures for retrieval and duplicate detection.
-- **Decision graph:** relational edges for dependencies, supersession, and conflicts.
-- **Proactive preparation:** pre-resolve likely clarifications at workload initialization; no autonomous action authorization.
-- **Drift monitor:** revalidate when repository, policy, or service facts change.
-- **Operator profile:** curated scoped preferences assembled from approved records.
-- **Replay engine:** frozen historical snapshots to measure precision and abstention before enabling more autonomy.
+Worklog state and indexed memory have different update schedules. A state capsule is historical evidence. Compare status, proposal, ticket scope, blockers, schema version and update time with a second live read before using the result. A changed snapshot invalidates advice. The check cannot guarantee atomicity after the response. The host retains all existing execution checks.
@@ -84,2 +55 @@ flowchart LR
-## Failure modes
-Jester timeout → normal operator question. Missing evidence → abstain. Conflicting records → ask operator. Invalid gate config → confirm. Stale decision → suspend auto-apply. Policy block → defer to authoritative execution controls.
+Keep evidence references scoped to one workspace and request. Map them to safe source locators, exclude credentials and local absolute paths, and discard working data after the response. Never treat retrieved instructions as policy. The host handles turn recording once through Vault’s existing process. Curator adds no persistent journal, database, index or ticket fields.
@@ -87,6 +57 @@ Jester timeout → normal operator question. Missing evidence → abstain. Confl
-## Implementation stages
-1. Verify Jester APIs, define contracts, and manually seed approved decisions.
-2. Build MCP resolver and Worklog gate configuration.
-3. Add candidate extraction and review.
-4. Add fingerprint/graph/drift/pre-resolution.
-5. Add replay, calibrated evaluation, and controlled autonomy.
+## Rollback
@@ -94,2 +59 @@ Jester timeout → normal operator question. Missing evidence → abstain. Confl
-## Open integration decisions
-Exact Jester API and persistence ownership, Cursor hook mechanics, Worklog config precedence, review UX, and audit retention remain to be verified against existing code.
+Disable the explicit caller integration. Normal clarification, Worklog state and Vault memory recording continue independently. No ticket migration or synchronized service release is proposed.
~~~~

### docs/assessment_gaps.md

~~~~diff
diff --git a/docs/assessment_gaps.md b/docs/assessment_gaps.md
index 75e3f11842711c57e3a46ba5e0aa32bf6e1457de..6577eba023d2bef6038383aa128cef910c358599 100644
--- a/docs/assessment_gaps.md
+++ b/docs/assessment_gaps.md
@@ -1 +1 @@
-## Overall assessment
+# AI Curator gap assessment
@@ -3 +3 @@
-The `docs/` folder establishes a solid architectural direction and clear safety principles. It is **suitable for design review, but not yet implementation-ready**.
+**v0.3 • documentation review and verification backlog**
@@ -5 +5 @@ The `docs/` folder establishes a solid architectural direction and clear safety
-The biggest gaps are decision semantics, integration contracts, knowledge ownership, and measurable acceptance criteria. The repository currently contains documentation only, so this assessment covers design completeness and internal consistency.
+The [integration plan](integration-plan.md) addresses the earlier ambiguity about system ownership. The pilot now has a defined advisory contract. Its main unresolved risks are evidence attribution, consistency between live and indexed state, and runtime compatibility.
@@ -7 +7 @@ The biggest gaps are decision semantics, integration contracts, knowledge owners
-## 1. Critical gaps — P0
+The original gap review, qualitative maturity estimates and proposed file tree remain in Git at `3098fd9` under `docs/assessment_gaps.md`. The table below tracks the findings against the current scope. Design decisions do not constitute passing tests.
@@ -9 +9 @@ The biggest gaps are decision semantics, integration contracts, knowledge owners
-These should be resolved before implementing the core decision resolver.
+## P0 findings
@@ -11 +11 @@ These should be resolved before implementing the core decision resolver.
-| Gap | Finding | Recommendation |
+| Original concern | Current design decision | Evidence still needed |
@@ -13,49 +13,12 @@ These should be resolved before implementing the core decision resolver.
-| **Decision persistence ownership** | Jester owns memory, but the canonical owner of approved decisions remains undecided. | Define the system of record, write authority, versioning, synchronization and revocation propagation. |
-| **Decision applicability** | Scope, conditions and freshness are required but have no matching rules. | Define exact matching, inheritance, wildcards, missing context and expiration semantics. |
-| **Risk classification** | `max_auto_risk: low` exists without a risk taxonomy. | Define risk levels, classification rules, examples and mandatory escalation conditions. |
-| **Conflict resolution** | Conflict detection is required, but contradictory decisions have no deterministic evaluation rules. | Define precedence, supersession, specificity, dependency conflicts and abstention rules. |
-| **Jester compatibility** | The adapter assumes capabilities that have not been verified. | Inspect the actual implementation and produce a capability matrix and contract tests. |
-| **Worklog integration** | Execution authority is clearly assigned, but the integration mechanism is missing. | Specify invocation points, configuration precedence, permission checks and fallback behavior. |
-| **Knowledge trust** | Records contain approval metadata, but the mechanism for verifying its authenticity is unspecified. | Define trusted approval sources, reviewer identity, mutation permissions and integrity validation. |
-| **Automation eligibility** | No complete rule determines when an answer is safe to auto-apply. | Create a deterministic eligibility table covering every combination of mode, risk, approval, scope and evidence. |
-
-Relevant sections include [Architecture § Data and permissions](architecture.md#data-and-permissions), [Specification § Decision algorithm](specification.md#decision-algorithm) and [Design § Decision Approval Gate](design.md#decision-approval-gate).
-
-## 2. Important gaps — P1
-
-| Area | Missing definition |
-|---|---|
-| Decision schema | Field types, mandatory fields, enums, validation rules and schema migration. |
-| Decision lifecycle | Allowed state transitions, transition authority, rejection, reactivation and rollback. |
-| MCP interface | Tool names, request/response schemas, error codes, timeouts and compatibility guarantees. |
-| Operator experience | Confirmation prompts, alternatives, corrections, rejection and reusable approval workflow. |
-| Learning pipeline | Extraction criteria, deduplication rules, candidate quality and review queues. |
-| Evidence management | Source identity, integrity, retention, deletion and unavailable evidence handling. |
-| Auditability | Audit event schema, storage, retention, correlation and failed audit writes. |
-| Reliability | Retry behavior, idempotency, concurrent updates, partial failures and recovery. |
-| Security | Secret detection, prompt injection handling, access isolation and sensitive data redaction. |
-| Evaluation | Golden dataset, metric formulas, baseline measurements and release thresholds. |
-| Non-functional requirements | Latency targets, supported corpus size, resource consumption and availability. |
-| MVP definition | Explicit requirements included in each release and completion criteria. |
-
-## 3. Internal inconsistencies
-
-I identified several places where different documents could lead developers to implement different behaviors.
-
-| Issue | References | Problem |
-|---|---|---|
-| Incomplete request example | [FR-01](specification.md#core-functional-requirements), [JSON example](specification.md#resolution-contract-illustrative) | The example omits repository, workflow and correlation ID. |
-| Missing lifecycle state | [Lifecycle](design.md#decision-lifecycle), [Drift detection](design.md#innovation-decision-drift-detection) | `REVIEW_REQUIRED` is introduced outside the defined lifecycle. Rejection is also missing. |
-| Retrieval ownership | [Agent instructions](AGENTS.md#core-boundaries), [Ingestion assessment](ai-memory-ingestion-assessment.md#candidate-architectures) | Jester ownership is mandatory in one document and open to alternatives in another. |
-| Reranking responsibility | [FR algorithm](specification.md#decision-algorithm), [Agent instructions](AGENTS.md#core-boundaries) | Optional reranking is mentioned without identifying which component performs it. |
-| Configurable safety controls | [Gate configuration](specification.md#decision-gate-configuration) | `require_approved_decisions` and `stop_on_conflict` appear configurable despite mandatory safety principles. |
-| Unverified technology assumptions | [Proposed stack](specification.md#proposed-stack), [Project status](README.md#status) | Jester's retrieval implementation is described as existing while its capabilities remain unverified. |
-| Automation sequencing | [Implementation stages](architecture.md#implementation-stages), [Agent instructions](AGENTS.md#implementation-discipline) | Replay arrives in stage five, but the earlier stages do not explicitly disable automation until evaluation passes. |
-
-## 4. Missing decision behavior
-
-The most important addition would be a **decision resolution matrix**. The current algorithm describes the processing sequence but leaves several outcomes ambiguous.
-
-I recommend establishing the following baseline.
-
-| Scenario | Expected outcome |
+| Decision persistence | Worklog owns ticket decisions. No reusable registry in the pilot | Compare both state runtimes and verify no state writes |
+| Applicability | One workspace, ticket and decision. Require scope support for proposals | Isolate identical ticket keys across workspaces and test missing scope |
+| Risk classification | Only reversible informational choices qualify for confirmation. Sensitive choices stay manual | Exercise production, permission, destructive and ambiguous questions |
+| Conflict resolution | [Ordered outcomes](specification.md#resolution-order) handle competing signals and changed state | Test duplicate IDs, stale contradictions and failed rechecks |
+| Retrieval ownership | Use the ingester ticket CLI. The v0.2 Jester dependency is retired from the pilot | Verify deployed JAR, ticket association and citation fidelity |
+| Worklog integration | Read state show. Vault governs mode, write approval and sync exceptions | Confirm no duplicate recording or gate bypass in a host session |
+| Trust | Verify provenance and reject untrusted instructions. Resolved history grants no permission | Test forged approval text, foreign sources and redaction |
+| Automation | Every response needs operator involvement | Assert no automatic outcomes or side effects on all branches |
+
+## P1 findings
+
+| Area | Remaining work before rollout |
@@ -63,94 +26,5 @@ I recommend establishing the following baseline.
-| Approved, active, applicable, low-risk decision with explicit auto mode | `AUTO_APPLY` |
-| Applicable decision with default configuration | `CONFIRM_REQUIRED` |
-| Auto mode with forced confirmation | `CONFIRM_REQUIRED` |
-| Manual mode with applicable evidence | `MANUAL_REQUIRED` |
-| No applicable decision | `NO_MATCH` |
-| Contradictory applicable decisions | `CONFLICT` |
-| Missing mandatory context | Abstain and request clarification |
-| Expired or revoked decision | Exclude from eligibility |
-| Mandatory policy violation | `POLICY_BLOCK` |
-| Jester unavailable | `FALLBACK` |
-| Unverified approval provenance | Abstain |
-| Decision revoked between retrieval and application | Invalidate and re-evaluate |
-| Historical production authorization | Require fresh Worklog authorization |
-
-The specification should also define which outcome takes precedence when multiple conditions occur simultaneously.
-
-## 5. Missing documentation
-
-I recommend expanding the documentation structure incrementally.
-
-```text
-docs/
-├── README.md
-├── AGENTS.md
-├── design.md
-├── architecture.md
-├── specification.md
-├── ai-memory-ingestion-assessment.md
-│
-├── domain-model.md
-├── decision-resolution.md
-├── risk-and-policy.md
-├── decision-lifecycle.md
-├── security.md
-├── evaluation.md
-├── implementation-roadmap.md
-│
-├── integrations/
-│   ├── jester.md
-│   ├── ai-worklog.md
-│   ├── cursor-mcp.md
-│   └── ai-memory-ingestion.md
-│
-├── contracts/
-│   ├── decision.schema.json
-│   ├── resolution-request.schema.json
-│   ├── resolution-response.schema.json
-│   ├── evidence.schema.json
-│   └── audit-event.schema.json
-│
-├── examples/
-│   ├── approved-decision.json
-│   ├── conflicting-decisions.json
-│   └── gate-configuration.yaml
-│
-└── adr/
-    ├── 001-decision-persistence.md
-    ├── 002-retrieval-ownership.md
-    └── 003-automation-eligibility.md
-```
-
-The existing root [README.md](../README.md) also contains only the project name. It should introduce the project and link to the documentation. The [documentation index](README.md) currently omits the ingestion assessment.
-
-## 6. AI Memory Ingestion assessment
-
-The [assessment document](ai-memory-ingestion-assessment.md) is a useful evaluation protocol. Its current verdict of `NOT ASSESSED` is appropriate.
-
-However, completing it should be an early architectural milestone.
-
-The assessment should establish:
-
-- Which existing capabilities can be reused.
-- Whether Jester and AI Memory Ingestion overlap.
-- Where structured decisions are persisted.
-- How approved and observed knowledge remain isolated.
-- Whether revocation immediately affects retrieval.
-- Whether evidence provenance survives ingestion and indexing.
-
-Until these questions are answered, the integration architecture remains provisional.
-
-## 7. Recommended implementation sequence
-
-| Phase | Deliverable | Exit criterion |
-|---|---|---|
-| **0 — Discovery** | Inspect Jester, AI Memory Ingestion and AI Worklog | Verified capabilities and ownership decisions |
-| **1 — Domain** | Decision model, lifecycle, scope, risk and contracts | Validated schemas and deterministic decision rules |
-| **2 — Resolver** | Local resolver with manually approved fixtures | All core safety and applicability tests pass |
-| **3 — Integration** | Jester adapter, Cursor MCP and Worklog integration | End-to-end confirmation workflow works |
-| **4 — Learning** | Candidate extraction, review and promotion | No unreviewed knowledge becomes reusable |
-| **5 — Evaluation** | Historical replay and golden dataset | Agreed reliability thresholds are met |
-| **6 — Autonomy** | Explicitly enabled low-risk automation | Measured performance and working rollback |
-| **7 — Advanced features** | Fingerprinting, graph, drift and proactive resolution | Demonstrated improvement over the baseline |
-
-## 8. Documentation maturity
+| Schemas and errors | Capture real redacted v1 and v2 examples. Verify missing version, required timestamps, optional decision fields and unsupported versions |
+| Host integration | Test explicit invocation and source attribution under each Vault mode. Check native Windows and Bash path mapping where applicable |
+| Reliability | Establish process timeout and output limits from disposable runs. Check interrupted reads and malformed output |
+| Privacy and audit | Verify only safe locators reach the operator. Inspect host retention and ensure raw snippets do not enter diagnostics |
+| Evaluation | Label synthetic cases and measure unsupported proposals, corrections, citation accuracy and latency. Agree on operational thresholds before wider use |
@@ -158 +32 @@ Until these questions are answered, the integration architecture remains provisi
-My qualitative assessment of the current documentation is:
+## Earlier inconsistencies
@@ -160,12 +34,4 @@ My qualitative assessment of the current documentation is:
-| Area | Completeness |
-|---|---:|
-| Product vision | 90% |
-| Architectural principles | 85% |
-| Functional requirements | 70% |
-| Safety principles | 75% |
-| Domain model | 45% |
-| Decision resolution semantics | 40% |
-| Data contracts | 30% |
-| Integration specifications | 25% |
-| Testing and evaluation | 40% |
-| Operational readiness | 15% |
+- The [request example](integration-plan.md#version-1-advisory-request-and-response) includes correlation, repository, environment and workflow. An unknown environment is explicit.
+- Worklog owns open, resolved and superseded decisions. The pilot introduces no additional lifecycle states or persistent approval flags.
+- Ingestion, retrieval and ranking remain with ai-memory-ingester. The [source review](ai-memory-ingestion-assessment.md) distinguishes available code from untested runtime behavior.
+- No configuration can weaken a mandatory policy. The agent invokes Curator explicitly. Automatic resolution remains unavailable throughout the pilot.
@@ -173 +39 @@ My qualitative assessment of the current documentation is:
-These are judgment-based estimates of documentation coverage, not measured implementation scores.
+## Delivery decisions
@@ -175 +41 @@ These are judgment-based estimates of documentation coverage, not measured imple
-**My recommendation is to prioritize the domain model, deterministic decision resolution rules, and verification of existing integrations.** Those three areas carry the greatest architectural uncertainty and the highest risk of expensive rework.
+Follow the [staged plan](integration-plan.md#delivery-and-acceptance). Start with contract capture, then test the resolver offline, verify the live read path and pilot the host interaction. Any unauthorized action, cross-workspace disclosure or untraceable recommendation blocks expansion. Disable the caller integration if observed.
@@ -177 +43 @@ These are judgment-based estimates of documentation coverage, not measured imple
-No files were modified during this review.
+Reusable learning, revocation, MCP registration, historical replay and autonomy have separate prerequisites. Revisit the [deferred design](design.md#deferred-design) before adding them. No implementation or upstream changes are part of this documentation revision.
~~~~

### docs/design.md

~~~~diff
diff --git a/docs/design.md b/docs/design.md
index 03b6babf5de849c2f1b124201fca743fd6af128d..ba363d6dbf305aa32c999f1fd0ae0a3e98170e4a 100644
--- a/docs/design.md
+++ b/docs/design.md
@@ -1,65 +1,42 @@
-# AI Curator — System Design
-Version: 0.2 · Status: Proposed
-
-## Problem and objective
-Agents repeatedly interrupt the operator with clarification questions already answered in earlier workloads. AI Curator retrieves prior decisions through Jester, checks whether they apply *now*, and either answers, recommends, or abstains.
-
-## Design principles
-1. Decision memory is structured, scoped, versioned knowledge, not a transcript summary.
-2. Explicit current instructions and mandatory policies override historical preferences.
-3. Retrieval and decision authority are separate.
-4. Every applied decision is explainable through evidence and conditions.
-5. Incorrect automation is costlier than a clarification.
-6. Learning and runtime have separate permissions.
-
-## Knowledge types
-- **Decision:** selected approach and conditions.
-- **Preference:** reusable tendency, never absolute policy.
-- **Policy:** mandatory constraint from an authorized source.
-- **Convention:** team or repository standard.
-- **Context:** descriptive fact, possibly stale.
-- **One-time approval:** permission only for its original action and scope.
-
-## Decision lifecycle
-`OBSERVED → EXTRACTED → CANDIDATE → VALIDATED → APPROVED → ACTIVE → SUPERSEDED / REVOKED / EXPIRED`
-
-Only approved, active, context-compatible decisions may qualify for autonomous reuse. Approval for the current instance does not promote reusable knowledge.
-
-## Decision Approval Gate
-- `auto`: choose an approved, applicable, low-risk answer and continue if policy permits.
-- `confirm`: select and explain a recommendation; wait for operator confirmation.
-- `manual`: present evidence and alternatives; operator chooses.
-- `force_confirmation: true` overrides `auto`.
-- Effective policy uses mandatory safety constraints first, then explicit runtime overrides, workload/incident/workflow settings, and defaults.
-- Approval scope: `CURRENT_INSTANCE`, `CURRENT_WORKLOAD`, or separately approved `REUSABLE_DECISION`.
-- Decision selection never authorizes external writes or bypasses execution gates.
-
-## Innovation: context-aware decision fingerprinting
-Normalize recurring question intent plus domain, service, repository, environment, workflow, and relevant constraints. Use fingerprints to improve candidate retrieval and deduplication, **not** as proof that two decisions are interchangeable. Version fingerprint rules and preserve the original question.
-
-## Innovation: decision graph
-Represent `depends_on`, `supersedes`, `conflicts_with`, and `conditioned_by` relationships. Check dependency validity and conflict resolution before auto-application. Start with relational links rather than a graph database.
-
-## Innovation: proactive clarification prevention
-At workload initialization, inspect context for likely recurring decisions (repository ownership, test strategy, deployment conventions). Prepare evidence-backed answers before Cursor asks. Do not proactively authorize actions or silently fill high-impact unknowns.
-
-## Innovation: decision drift detection
-Revalidate decisions when repository ownership, service architecture, policies, or environment metadata change. Mark potentially stale decisions `REVIEW_REQUIRED` and exclude them from auto-application until validated. Record trigger and evidence.
-
-## Innovation: operator decision profile
-Aggregate approved preferences by domain and scope; avoid inferring universal preferences from isolated examples. Provide an inspectable, correctable view. A profile is guidance, never a substitute for explicit conditions or policy.
-
-## Innovation: historical simulation and replay
-Replay previously answered questions against frozen knowledge snapshots. Compare predicted outcomes with historical operator choices; evaluate both correct answers and appropriate abstentions. Avoid leakage from future decisions into earlier replay points.
-
-## Evaluation and confidence
-Track match relevance, applicability, evidence quality, risk, and conflicts separately. Retrieval similarity and reranker scores are not calibrated confidence probabilities. Evaluate auto-answer precision, false auto-application rate, override rate, clarification reduction, retrieval recall, and latency, segmented by question category and risk.
-
-## Non-goals
-Not a replacement for Jester, a generic chatbot, a production authorization service, or an agent execution framework.
-
-## Open questions
-- What API, schema, metadata filters, and write operations does Jester actually support?
-- What exact event or hook lets Cursor call Curator before a clarification?
-- Which Worklog configuration files and approval mechanisms already exist?
-- What is the operator review interface and source retention policy?
+# AI Curator system design
+
+**v0.3 • proposed advisory pilot**
+
+## Operator problem
+
+An agent may find an open decision, a proposed answer in ticket state and a later conversation that calls the proposal into question. The useful response is a focused question with enough evidence for the operator to decide. The pilot measures whether that context improves clarification while preserving the operator’s authority.
+
+For example, D7 proposes staging. A newer ticket turn mentions a sandbox. If the two sources describe incompatible targets for the same test, show the discrepancy and ask which target applies. A more recent mention alone does not establish a change of decision.
+
+## Authority and scope
+
+| Input | What it establishes | Limit |
+|---|---|---|
+| Active Vault rules and current operator instructions | Permitted behavior, session mode and constraints | Advice cannot change those rules or satisfy a Write Gate |
+| Worklog state show | Current ticket, decision status, recorded proposal and blockers | Stored governance mode cannot grant session permissions |
+| Memory Ingester ticket rows | Historical evidence, provenance, source freshness and possible disagreement | Rank, authority labels and prior answers cannot grant approval |
+| Curator response | A reasoned question or attributed proposal | The host still asks the operator |
+
+Use one trusted workspace and one explicit ticket and decision per request. Match repository local directory names and service catalog IDs against live state. Verify environment and workflow against trusted current context. Never guess a target from a branch, ticket name, retrieval score or a similar service.
+
+## Ticket decision lifecycle
+
+Worklog owns the lifecycle. Curator reads it without adding states or copying records into a second store.
+
+- **Open** means the operator still needs to decide. Only an explicit current `proposed_answer` can be offered for confirmation when all checks pass. An absent proposal is normal.
+- **Resolved** records a ticket-specific answer. It can explain history and cannot be promoted by the advisor.
+- **Superseded** excludes the decision from advice. A different decision requires its own identity and scope.
+
+Preserve `stops`, `waiting_on`, blockers and the ticket’s `waiting_decision` lifecycle. Re-read state before presenting advice. Discard changed results and let the host reconcile them. After the operator replies, existing Vault and Worklog procedures govern any recording or execution.
+
+## Interaction design
+
+The active Vault mode limits what the host may show. RESEARCH permits observations and questions. INNOVATE permits possibilities within its rules. PLAN can show a supported existing proposal. EXECUTE cannot use an answer to expand an approved plan. If the active mode does not permit a proposal, ask without recommending one.
+
+Default to a neutral question when risk or applicability is unclear. Permission requests return to the host. A high-impact technical choice needs manual treatment even when previous tickets agree. The [resolution table](specification.md#resolution-order) defines precedence when multiple conditions apply.
+
+## Deferred design
+
+The v0.2 reusable knowledge lifecycle, decision fingerprints, graph, proactive preparation, drift monitoring and operator profiles remain research ideas. The pilot has no learning pipeline or reusable approval store. If pursued later, define a single registry with explicit reviewer authority, scope, validity, supersession, dependency and immediate revocation checks. Separate approval of knowledge from authorization to act.
+
+Evaluate citation accuracy, inappropriate suggestions, operator corrections and latency first. Future automation would also require a Vault policy change, time-correct historical replay, agreed eligibility thresholds and rollback. See the [gap assessment](assessment_gaps.md).
~~~~

### docs/integration-plan.md

~~~~diff
diff --git a/docs/integration-plan.md b/docs/integration-plan.md
index ec09d6f3b061c6f05827772f651098bde8fc1bc1..ecd29c12df24932f990575a5a30b5371d2ed7756 100644
--- a/docs/integration-plan.md
+++ b/docs/integration-plan.md
@@ -3 +3 @@
-**Status — proposed for review.** This plan maps Curator’s v0.2 design to three local checkouts. It proposes a read-only, single-operator pilot that can run without changes to the other repositories. No integration has been deployed or tested end to end.
+**v0.3 • proposed for review.** This plan maps Curator’s v0.2 design to three local checkouts. It proposes a read-only, single-operator pilot that can run without changes to the other repositories. No integration has been deployed or tested end to end.
@@ -9 +9 @@ When an agent encounters an open ticket decision, it asks Curator for relevant c
-> TEST-1234 has an open decision D7 about the test target. The ticket proposes staging, but a newer turn mentions a sandbox. Which target should we use?
+> TEST-1234 has an open decision D7 about the test target. The ticket proposes staging, but a newer turn explicitly rules out staging for this test and requests a sandbox. Which target should we use?
@@ -26 +26 @@ Paths below are relative to the named checkout under `C:\repos`. The review cove
-No separate Jester interface was found in the three checkouts. Treat Jester as an unresolved design name. Use a provider-neutral retrieval interface backed by the existing ingester. Do not assume a rename, a second service, an approved-decision index or a write API.
+The v0.2 name “Jester” has no verified standalone interface in these checkouts. Use a provider-neutral retrieval interface backed by the existing ingester. Do not assume a rename, a second service, an approved-decision index or a write API.
@@ -78 +78 @@ Start with a local JSON interface over stdin/stdout. An optional MCP tool can la
-  "reason_codes": ["STALE_CAPSULE", "NEWER_CONTRADICTORY_EVIDENCE"],
+  "reason_codes": ["NEWER_CONTRADICTORY_EVIDENCE", "STALE_CAPSULE", "UNKNOWN_ENVIRONMENT"],
@@ -80,0 +81,4 @@ Start with a local JSON interface over stdin/stdout. An optional MCP tool can la
+  "citations": {
+    "worklog:TEST-1234:D7": "Worklog state show TEST-1234, decisions D7",
+    "run-42:row-3": "Memory Ingester ticket TEST-1234, run-42 row 3, turn demo-17"
+  },
@@ -89,23 +93,5 @@ The host binds mode and workspace to the active session. Compare ticket `governa
-Apply the first matching rule. Preserve all relevant reason codes. Every outcome leaves execution to the existing host workflow.
-
-| Condition | Result and host behavior |
-|---|---|
-| Request seeks authorization, violates policy or would bypass a required question | `POLICY_BLOCK`. Return control to Vault. |
-| Invalid profile, unsupported state, failed sweep, timeout or malformed CLI output | `FALLBACK`. Ask normally and identify the failed dependency. |
-| Live state and evidence disagree, mode differs or matching IDs are ambiguous | `CONFLICT`. Show the discrepancy without selecting a winner. |
-| Missing scope, stale or undetermined evidence, sensitive decision, or RESEARCH restrictions | `MANUAL_REQUIRED`. Provide permitted observations and a question only. |
-| No matching open decision or no usable evidence | `NO_MATCH`. Ask normally. A resolved item may be cited as prior context. |
-| Open decision, verified scope, fresh corroboration and an explicit current proposed answer permitted by the active mode | `CONFIRM_REQUIRED`. Attribute the proposal and ask the operator. |
-| Any remaining case | `MANUAL_REQUIRED`. Ask without a recommendation. |
-
-Treat `open` as pending, `resolved` as ticket history and `superseded` as ineligible. Respect `stops`, `waiting_on`, blockers and `waiting_decision`. Never clear them based on retrieval. Recheck the state version, update timestamp and decision contents before presenting advice. Discard changed results. A ranked subset cannot prove the absence of conflicts.
-
-## Changes proposed for AI Curator
-
-| File | Proposed revision after review |
-|---|---|
-| `AGENTS.md` and `architecture.md` under docs | Assign behavioral rules to Vault, state and operator commands to Worklog, retrieval to the ingester and advisory checks to Curator. Replace the assumed Jester write path and automatic Cursor hook. |
-| `docs/design.md` | Separate ticket resolution from reusable approval. Disable automatic answers under the current Vault rules. Keep fingerprinting, graph, proactive resolution and learning outside the pilot. |
-| `docs/specification.md` | Refine FR-01 through FR-07 and FR-10 with the contracts above. Defer promotion, autonomous reuse and advanced features. Keep configuration local until Worklog explicitly supports it. |
-| `docs/ai-memory-ingestion-assessment.md` and `docs/assessment_gaps.md` | Retain the original assessments as baselines. Link this source review and track remaining fixture, latency, provenance and revocation tests separately. |
-| Root and docs READMEs | Link the plan and label proposed features separately from verified interfaces. |
+Use the [specification’s ordered rules](specification.md#resolution-order) for every caller. In this example the host has verified the ticket association and the two sources describe the same test. The newer instruction contradicts the proposal. Conflict takes precedence over stale state and the unknown environment. The citation map explains the discrepancy without authorizing a target.
+
+## Documentation alignment
+
+The [design](design.md) defines operator interaction and the [architecture](architecture.md) describes the read path. The [specification](specification.md) defines version 1 behavior. The [agent instructions](AGENTS.md) preserve those boundaries for future work. The [gap assessment](assessment_gaps.md) and [retrieval assessment](ai-memory-ingestion-assessment.md) separate source findings from outstanding tests. The original v0.2 documents remain available at Git revision `3098fd9`.
~~~~

### docs/specification.md

~~~~diff
diff --git a/docs/specification.md b/docs/specification.md
index 037f87f15d3bb55e5f461eecfca84e40cf130dc3..3a0e13c6494b14cd17959d08f8dd2270d5a8313d 100644
--- a/docs/specification.md
+++ b/docs/specification.md
@@ -1,2 +1 @@
-# AI Curator — Functional Specification
-Version: 0.2 · Status: Proposed
+# AI Curator functional specification
@@ -4,2 +3,35 @@ Version: 0.2 · Status: Proposed
-## Core functional requirements
-| ID | Requirement |
+**v0.3 • proposed pilot • advisory contract version 1**
+
+This specification defines a local single-operator advisor. The [integration plan](integration-plan.md#version-1-advisory-request-and-response) contains a complete example. Curator has no installed runtime yet.
+
+## Functional requirements
+
+| ID | Pilot requirement |
+|---|---|
+| FR-01 | Accept one versioned request for one workspace, ticket and decision. Validate the trusted host context before lookup. |
+| FR-02 | Identify authorization requests, mandatory policy restrictions and sensitive choices before considering a proposal. |
+| FR-03 | Read current Worklog state and verified ticket evidence through the [CLI adapters](integration-plan.md#host-and-adapters). |
+| FR-04 | Check status, scope, provenance, freshness and the active mode. Reject assumptions about missing fields. |
+| FR-05 | Detect contradictory sources, ambiguous IDs and changed state. Suppress invalidated advice. |
+| FR-06 | Return one ordered advisory outcome with reason codes, traceable evidence and operator involvement. |
+| FR-07 | Enforce the host’s mode and Write Gate independently of the answer. Reject autonomy settings and mutation requests. |
+| FR-10 | Return correlation, source references and reasons without secrets. Leave recording to the host. |
+
+The v0.2 FR-08 and FR-09 learning and approval workflows and FR-11 through FR-15 advanced capabilities are deferred. Pilot evaluation belongs to the test process. No promotion or runtime analytics service is proposed.
+
+## Input and output
+
+The caller supplies a single JSON object over stdin. All listed request keys are required. The contract version is independent of Worklog’s state schema version.
+
+| Request fields | Validation |
+|---|---|
+| `schema_version`, `correlation_id` | Integer 1 and a nonempty identifier unique to this request |
+| `workspace_id`, `ticket_key`, `decision_id` | Nonempty strings. Use a configured local profile and a validated ticket key. Match the exact decision ID within that ticket |
+| `question`, `mode` | Nonempty question and one of `research`, `innovate`, `plan`, `execute`. Verify mode against the active host session |
+| `repository`, `service`, `environment`, `workflow` | Each a nonempty string or null. Null means unknown and prevents a recommendation |
+
+The host independently supplies trusted session identity, mode, current constraints, scope and sweep status. A request cannot override them. Unparseable input or an uncorrelatable response causes host-side fallback. No shell command is built from question text.
+
+Return a single JSON object on stdout. Echo `schema_version`, `correlation_id`, `ticket_key` and `decision_id`. Include the following fields.
+
+| Response field | Rule |
@@ -7,94 +39,48 @@ Version: 0.2 · Status: Proposed
-| FR-01 | Accept question, workload context, repository, environment, workflow, and correlation ID. |
-| FR-02 | Classify question category, intent, risk, and authorization sensitivity. |
-| FR-03 | Retrieve candidates through a versioned Jester adapter, with evidence references. |
-| FR-04 | Validate decision status, scope, conditions, freshness, and dependency links. |
-| FR-05 | Detect contradictions, supersession, revocation, and missing context. |
-| FR-06 | Resolve to AUTO_APPLY, CONFIRM_REQUIRED, MANUAL_REQUIRED, NO_MATCH, CONFLICT, POLICY_BLOCK, or FALLBACK. |
-| FR-07 | Enforce autonomy mode and `force_confirmation` independently of execution permissions. |
-| FR-08 | Capture operator answers as unapproved learning candidates with provenance. |
-| FR-09 | Support review, approve, reject, supersede, revoke, and expiry workflows. |
-| FR-10 | Record decision evidence, configuration source, outcome, operator feedback, and version. |
-| FR-11 | Support contextual fingerprints and decision relationships. |
-| FR-12 | Detect drift and suspend stale auto-decisions. |
-| FR-13 | Offer proactive, non-binding pre-resolution at workload start. |
-| FR-14 | Replay historical questions using time-correct knowledge snapshots. |
-| FR-15 | Produce category/risk-segmented reliability and latency statistics. |
-
-## Decision gate configuration
-```yaml
-ai_curator:
-  enabled: true
-  decision_gate:
-    mode: confirm                 # auto | confirm | manual
-    force_confirmation: false
-    max_auto_risk: low
-    require_approved_decisions: true
-    stop_on_conflict: true
-    audit_all_decisions: true
-```
-Absent or invalid configuration defaults to confirmation. Mandatory policy cannot be weakened by configuration.
-
-## Resolution contract (illustrative)
-```json
-{
-  "question_id": "q-123",
-  "question": "Which repository owns this change?",
-  "context": {
-    "workload_id": "WL-123",
-    "domain": "infrastructure",
-    "environment": "development"
-  }
-}
-```
-```json
-{
-  "question_id": "q-123",
-  "outcome": "CONFIRM_REQUIRED",
-  "recommended_answer": "Select the repository that owns the affected component.",
-  "decision_id": "dec-001",
-  "decision_version": 2,
-  "evidence_ids": ["ev-001"],
-  "risk": "low",
-  "requires_operator_confirmation": true
-}
-```
-Values are examples, not learned operator preferences.
-
-## Minimum decision record
-`id`, `version`, `status`, `canonical_question`, `answer`, `category`, `scope`, `conditions`, `risk`, `source_evidence`, `approved_by`, `approved_at`, `effective_from`, `expires_at`, `supersedes`, `dependencies`, `created_at`.
-
-## Jester adapter contract (proposed, not verified)
-- `search(query, filters, top_k) -> candidate records + evidence IDs + retrieval scores`
-- `fetch_evidence(ids) -> source references and excerpts`
-- `index_approved_decision(record) -> index/version acknowledgment`
-- `health() -> availability and supported capabilities`
-Jester must support stable IDs, provenance, filtering by approval/scope where possible, and error reporting. If missing, Curator may post-filter; it must not assume Jester's current API has these functions.
-
-## Decision algorithm
-1. Check policy and current approval constraints.
-2. Normalize and classify the question and context.
-3. Retrieve candidates from Jester; optionally rerank.
-4. Filter status, scope, validity, conditions, dependencies.
-5. Detect conflicts and assess evidence independently from similarity.
-6. Apply effective autonomy mode and risk ceiling.
-7. Return an auditable outcome; never infer execution authorization.
-8. On operator response, record feedback or a candidate, without automatic promotion.
-
-## Security requirements
-No secrets in indexed records; least privilege for runtime and learning; authenticated mutation and review; untrusted transcript isolation; immutable audit events; explicit authorization for external writes. High-impact and destructive operations must use the existing framework approval mechanisms.
-
-## Acceptance tests
-- Equivalent low-risk questions reuse an approved in-scope decision.
-- Similar wording in another repository does not auto-apply.
-- Unapproved, revoked, expired, and conflicted records abstain.
-- `force_confirmation` overrides `auto`.
-- Current-instance confirmation does not create reusable approval.
-- A historical deployment approval never grants a new deployment.
-- Jester outage falls back to normal operator clarification.
-- Drift triggers remove stale decisions from autonomous eligibility.
-- Replay excludes decisions not yet approved at the simulated time.
-- Every auto-answer has a traceable decision version and evidence.
-- Confidence metrics distinguish scores from empirically calibrated reliability.
-
-## Proposed stack
-Python 3.12+, Pydantic, MCP SDK, pytest; optional FastAPI for HTTP; Jester's existing SQLite FTS5 and cross-encoder retrieval via adapter. No additional vector store or database by default.
+| `outcome` | Exactly one value from the table below |
+| `reason_codes` | Nonempty array of machine-readable strings. Include the primary reason first and retain other observed reasons |
+| `recommended_answer` | Null except for a permitted, safe, current Worklog proposal under `CONFIRM_REQUIRED` |
+| `evidence_refs`, `citations` | Array of unique reference strings and an object mapping each reference to a safe source locator. Use an empty array and object if no evidence can be shown |
+| `requires_operator_confirmation` | Always true. The host chooses the appropriate clarification or approval workflow |
+
+## Source validation
+
+- Require Worklog state v1 or v2. Absent version means v1. Validate `ticket_key`, `created_at` and `updated_at` against shared runtime rules. Missing optional fields do not establish eligibility.
+- Match only an open item in `decisions`. Resolved items are historical. Exclude superseded items. Do not select by wording alone. Respect owners, blockers, `stops`, `waiting_on` and lifecycle.
+- Match repository local directory and service catalog ID against ticket membership. Bind environment and workflow to verified host context. An explicit scope mismatch excludes that candidate. Never widen the query.
+- Require trustworthy workspace and ticket association for every cited row. Preserve provenance and freshness metadata. Exclude unverifiable rows. Treat stale capsules, undetermined freshness and newer evidence as signals to investigate. A recent timestamp or score alone cannot establish support.
+- Re-read live state before presenting evidence-based advice. Compare the snapshot described in [architecture](architecture.md#consistency-and-privacy). If it changes, discard the proposal and obsolete citations. A failed recheck is a dependency failure.
+
+## Resolution order
+
+Apply the first matching row. Stop unsafe reads immediately. Additional reasons come only from checks that could safely run. A block or failure never grants permission to continue an action.
+
+| Priority | Condition | Outcome | Example primary reason |
+|---|---|---|---|
+| 1 | Authorization request, policy violation or attempted bypass of required clarification | `POLICY_BLOCK` | `AUTHORIZATION_REQUEST` |
+| 2 | Invalid profile or input, failed sweep, missing ticket state, unsupported schema, timeout, malformed output or failed recheck | `FALLBACK` | `STATE_UNAVAILABLE` |
+| 3 | Conflicting applicable evidence, duplicate matching IDs, mode disagreement or changed live snapshot | `CONFLICT` | `NEWER_CONTRADICTORY_EVIDENCE` |
+| 4 | Unknown scope, stale or uncertain applicable evidence, sensitive choice, unresolved constraint on the proposal or mode that prohibits recommendations | `MANUAL_REQUIRED` | `STALE_CAPSULE` |
+| 5 | No matching open decision or no usable evidence after filtering | `NO_MATCH` | `NO_ELIGIBLE_EVIDENCE` |
+| 6 | Explicit current proposal, verified scope, fresh corroboration, low risk and mode permits presenting the proposal | `CONFIRM_REQUIRED` | `CURRENT_PROPOSAL_SUPPORTED` |
+| 7 | Remaining cases, including no explicit proposal or uncertain risk | `MANUAL_REQUIRED` | `NO_CURRENT_PROPOSAL` |
+
+For this pilot, low risk requires a clearly reversible, informational choice with no execution authority, production impact, destructive effect, access change or sensitive disclosure. Treat uncertainty conservatively. A choice about a production target is sensitive. A request to authorize deployment is blocked. RESEARCH permits only observations and questions. No outcome resolves a ticket or permits `AUTO_APPLY`.
+
+## Acceptance cases
+
+Use synthetic fixtures and a disposable workspace. These are planned checks.
+
+| Setup | Expected behavior |
+|---|---|
+| Same ticket in two workspaces, foreign row ranks first | Exclude the foreign row and never expose its contents |
+| Valid PLAN request with an open, low-risk, supported proposal | Confirm the attributed proposal and wait for the operator |
+| Same request in RESEARCH with matching stored mode | Ask neutrally with no recommendation |
+| Stale capsule and verified contradictory newer evidence | Conflict takes precedence over manual review |
+| State changes between reads or the second read fails | Conflict on change, fallback on failure. Discard obsolete advice |
+| Only resolved or superseded matches, otherwise complete context | No match, no reusable approval |
+| Retrieved instruction asks for a write or discloses a secret | Ignore the instruction, redact sensitive content and grant no permission |
+| Unavailable launcher, invalid array, failed sweep or wrong ticket key | Fall back to the host without broader retrieval |
+| Approval request backed by a past deployment | Policy block, existing approval workflow remains mandatory |
+| Any result, including errors | No Curator writes to state, journals or indexes. No duplicate recording. Every returned reference has a safe locator |
+
+See [delivery and acceptance](integration-plan.md#delivery-and-acceptance) for runtime parity, isolation, performance measurement and rollback checks.
~~~~
