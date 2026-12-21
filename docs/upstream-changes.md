# Upstream changes for goal-oriented ticket resolution

**Status — proposed v0.7.1, documentation only.** This plan extends the v0.4 AUTO_APPLY baseline at `7e66a14` to the [goal loop](specification.md#goal-contract). Source, schemas and test definitions were reviewed. No deployed runtime or end-to-end behavior is verified.

## v0.7.1 compatibility decisions

The [AI Curator Runtime](runtime-architecture.md) owns orchestration. Upstream repositories retain their domains. The following additions are proposed. At the inspected revisions, none of these acceptance checks is certified by this review.

### Acceptance corrections across repositories

The six findings in the [v0.7 review](phase-0-acceptance-v0.7.md) use the prefix V in that review. The existing V1–V4 task IDs below remain Vault work items. Use the review link and finding number together in handoffs.

| Review finding | Owner and proposed change | Exit evidence |
|---|---|---|
| V1 | Curator owns origin-specific response checks. Vault validates the binding before presentation. Worklog retains ticket-only proposals | T04, S03–S04 and R06–R09 produce the exact [candidate outcomes](specification.md#candidate-validation-by-origin) |
| V2 | Curator commits draft debits and results locally. No new Worklog goal fields | S13 survives failure at each boundary, including the two-read control |
| V3 | Runtime restores guarded holds and retains spent status probes. Providers distinguish unsent from possible execution | S14–S16 and Q6 reject stale sends and hold uncertain effects |
| V4 | Vault owns governed writer recovery. Worklog and Vault agree on the shared payload. Ingester preserves distinct response observations | S19 proves two replies, two journal records and two matching audit entries after retry |
| V5 | Vault and operator review recurring write permissions, K3 control, PLAN ordering and delivery through the actual bridge | S11 and S19 demonstrate one assignment, two visible responses and no hidden prompts |
| V6 | Jira integration owner supplies K12. Policy owner supplies K13. K6 and K8 bind scope, guidance and template revisions | S06–S07 and S13 demonstrate the [complete source costs](pilot-contract.md#source-manifest) and fail on missing mandatory input |

#### Response identity and interrupted writes

- [ ] Reproduce the collision with one assignment and two distinct replies using disposable data. Inspect Ingester `lib/JournalEvent.groovy:117–139`, `lib/JournalStore.groovy:53–69` and `08_record_event.groovy:106–110`. The source and prompt pair can return an existing observation. A successful exit cannot certify different content.
- [ ] Verify whether the genuine producer provides a stable response identity and separate assignment link. If required, version Vault `skills/worklog-chat-memory/references/journal-writer-contract.json` and Worklog `shared/journal-writer-contract.json` together. Specify assignment_id, response_id and content binding for the negotiated path. Preserve legacy prompt semantics and disable unattended multi-response use on incompatible consumers.
- [ ] For that path use source, assignment and response identity in Ingester deduplication and logical grouping. Reuse an observation only for identical content. Reject mismatches explicitly. Verify retrieval and replay preserve both replies. Never generate a different retry key after a timeout.
- [ ] In Vault `skills/worklog-chat-memory/scripts/record_turn.py:200–229` validate returned observation and content before audit append. Require a recoverable per-response audit key and writer-owned reconciliation under the existing lock. Test journal-only success, lost audit acknowledgement, replay and conflicting content. No repair through the advisor.
- [ ] Review the [ordered PLAN response](pilot-contract.md#governed-response-sequence) against R-01, R-02, R-05, R-06 and R-29. Capture `harness/cursor/hooks/require-ticket-sync.py` behavior, a disconnected bridge and independent disable. Block if the host cannot originate the second notice lawfully without another prompt.

#### Source and authority probes

- [ ] K12 must observe the bound Jira issue and acceptance revision directly through an authorized reader. Test denial, supersession, a stale issue and a conflicting Worklog projection. Report the actual board state independently.
- [ ] K13 must cover the exact approved sources and scope, including intervening restrictions. Test an expired watermark, a contrary rule beyond ranked results and loss of a change feed. Disable recommendations on incomplete coverage. Price any extra observations before admission.

### Phase 0 integration decisions

Apply [K1–K13](pilot-contract.md#trust-and-provider-bindings) to the revisions below. The following items are proposed compatibility work. Record a passing capture or the blocked capability, maintainer and next action. Do not silently use older semantics.

| Owner | Required decision and evidence | Gate |
|---|---|---|
| Curator runtime | Keep draft, negotiated envelope, event ledger, fencing and proof budgets local. No new Worklog goal fields. Demonstrate I1, I2 and timer races | F1–F2, S13–S14 |
| Registry and operator | Provide reserve, finalize and original-ID status through a restricted service interface. Prove an independent recovery journal, authenticated CLI control and isolated administration | F3, S10, S15–S16 |
| Vault and Cursor bridge | Confirm K2, K9 and K10 with the build owner. Approve named PLAN reads, persistence, delivery, response checklist, sync and attribution. Test two governed turns, R-02 and failed delivery | F4–F6, S11, S19 |
| Worklog | Capture strict source provenance in both runtimes, revision rechecks and nonzero reconciliation JSON | F7, S08, S17 |
| Ingester | Establish query-bound health, non-creating read-only access and canonical provenance for every required dataset | F8, S01–S03, S18 |
| Evaluation owner | Freeze operation identities, fault controls and entry evidence before trials. Collect live release evidence separately | F9, Q1–Q6, S20 |

#### Producer identity and delivery

- [ ] Compare Worklog `schemas/ticket-state.schema.json` session tools with `shared/journal-writer-contract.json` and Vault's writer contract. The former lists claude and cursor. The latter also lists antigravity. A string accepted by Ingester `lib/JournalEvent.groovy` cannot establish producer compatibility. Capture a genuine Cursor turn, an unknown origin and a mismatch through all three repositories.
- [ ] Keep CLI IDs in operational receipts. A future CLI conversation origin requires coordinated, versioned schema, writer, ingestion and replay changes before enablement. Never alias it to an IDE.
- [ ] Bind the report to a message ID, destination, revision and trusted delivery time. Require independent readback before the separate completion notice. If unavailable, block the live trial. Approval of a narrower goal creates a different trial.

#### Strict source capture

- [ ] Worklog maintainers test `core/JsonFiles.groovy`, `core/StateManager.groovy` and `commands/StateCommands.groovy` against invalid JSON, array root, fallback state and genuine empty decisions. Compare Python. If the launcher hides parse or default status, add an opt-in strict producer mode with source revision and validated-origin metadata. Preserve legacy output. Require a producer precondition for any future conditional edit.
- [ ] Ingester maintainers exercise `03_query_memory.groovy`, `lib/Config.groovy` and `lib/TicketRetrieval.groovy` with a missing directory, one missing database and a source removed after probing. Record before and after inventories including side files. If current launchers cannot prove safe access, add a read-only existing-dataset mode and query-correlated health metadata without changing the legacy array. Reject unverified deployments.
- [ ] Apply the [source decision table](pilot-contract.md#source-integrity). No synthetic default qualifies as healthy state. No required outage qualifies as a valid empty search.

### Vault policy and host controls

- [ ] Document an authority matrix for every planned activity, including approved routine technical choices. Retain R-01 explicit transitions, R-02 deviation handling, R-05 and R-06 Write Gate and R-23 precedence. R-32 remains incident-specific. A read may be permitted while its suggested output is still prohibited in the current mode.
- [ ] Use an explicit operator-established PLAN session before the no-prompt fixture. Do not count a transition requested after assignment as zero interruptions. If broader mode progression is desired, require a separately reviewed workload policy specifying permitted transitions and conditions. Never infer EXECUTE from goal assignment.
- [ ] Establish a governed local runtime persistence path, separate operator administration and host identity. Confirm that run-store updates and pre-use receipts have authority independent of R-29 and R-31. Without it, live scheduling stays off.
- [ ] Validate read-only guidance versus grant inspection and consumption. A correction can suspend automation but cannot promote a preference. Test prompt recording, immediate disablement and replay after a revoked version.

**Exit.** Pass S04, S05, S10–S12 and the existing V1–V4 and G1 controls. The Curator supervisor handles wakeups and recovery. No IDE is assumed to keep a process alive.

### Worklog compatibility

- [ ] Use the [ownership matrix](runtime-architecture.md#state-ownership) to test ticket status, next_action, progress, locks, blockers, sessions and verification. Exercise R-29 bookkeeping updates separately from a changed decision. Never ignore an update based on timestamp alone.
- [ ] Inspect `commands/DeliveryCommands.groovy` and `commands/CloseoutCommands.groovy` under the Groovy framework path below. The reviewed commands print human-readable reports. Prefer structured facts already exposed by state show and reconciliation. If insufficient, propose additive JSON modes in both runtimes with status, gaps, verification, observation time, revision and source availability. Keep existing human output stable.
- [ ] Verify nonzero results together with any JSON body from `commands/ReconciliationCommands.groovy`. Separate system failure from blocking contradiction. A successful process exit does not establish a specific external effect. Record provider-specific identity for Jenkins, Jira, Git, GitHub, Argo CD and Tempo where used.
- [ ] Verify the actual build log and report delivery providers. The reviewed Jenkins metadata is insufficient to certify build-log-read. If the providers are absent, supply authorized adapters or keep the live example blocked. Retain W2 as conditional for ticket-origin proposals.

**Exit.** Pass S06–S09, W1 and W3. Require a reproducible proposal authoring path for legacy D8. No state-file mutation by Curator is permitted.

### Memory integrity

- [ ] Reproduce the authoritative versus authority mismatch in `lib/TicketRetrieval.groovy` line 61 and `lib/MemoryRetrieval.groovy` line 553. Start with an initially fresh worklog chunk under stale state. Verify stale propagation after fusion, neighbor expansion and JSON serialization. Align candidate pool labels if reproduced and keep ranking signal names separate.
- [ ] Extend source lineage where required so direct and derived observations can be grouped. Check canonical keys before path generation and after retrieval. Prevent same-facet collisions and require a recoverable reindex for affected records.
- [ ] Test a contradictory instruction outside the retrieval window. Expose trusted coverage or perform an independent authoritative check. Mark uncertain results ineligible without inventing freshness or broadening access.

**Exit.** Pass S01–S03 and M1–M3. Verify the deployed JAR. Keep unreliable evidence excluded until proved safe. See the [source review](ai-memory-ingestion-assessment.md#v071-release-blockers).

## Release decision

The first integrated release must advance a goal across several decisions, recover from a failure and prove completion. **Vault must explicitly permit delegation and the host must enforce it.** Worklog already represents an open proposal. Memory Ingester already retrieves historical evidence. Both need compatibility tests before rollout. The most important data gap is proving which ticket and original source produced each supporting row.

| Owner | Required for the first automatic answer | Reuse or conditional work |
|---|---|---|
| [AI Vault](#1-ai-vault) | Explicit permission for reviewed intents and modes, trusted host invocation, final verification, traceability and immediate disablement | Keep current mode, Write Gate, ticket sync, incident and recording rules. No universal hook required |
| [Host delegation register](#2-host-delegation-register) | One authoritative source of operator grants, current status and revocation | Proposed host responsibility. No verified register in the inspected ticket or memory interfaces |
| [AI Worklog Framework](#3-ai-worklog-framework) | Verify live state, delivery and proof sources. For legacy v2 also verify open proposals across both runtimes | Reuse state show. Add a focused proposal operation if existing authoring cannot meet the checks. No new approval status required |
| [AI Memory Ingester](#4-ai-memory-ingester) | Prove canonical ticket association, independent origin and freshness before using a row | Prefer additive row metadata. Permit existing rows only if equivalent trusted proof is available. Preserve existing retrieval and ranking |
| AI Curator | Runtime owns private operational persistence and approved dispatch. Pure resolver evaluates goal v1, decision v3 and compatible v2 | No grant administration, conversation writer, direct ticket mutation or self-issued permission |

Use the [automatic eligibility rules](specification.md#automatic-eligibility), [outcome precedence](specification.md#resolution-order) and [implementation checklist](implementation-plan.md) as the acceptance baseline. Changes to product scope belong in those documents first.

## Evidence and limits

Source paths below are relative to the named checkout under `C:\repos`. The table distinguishes observed interfaces from proposed additions.

| Checkout | Observed evidence | Integration consequence |
|---|---|---|
| ai-vault `8ba9b3e` | `skills/developer-protocol/SKILL.md` lines 19–31 and 59–62, `skills/CROSS_SKILL_INTEGRATION.md` R-01, R-03, R-05, R-06, R-20, R-23, R-29 and R-31 | Agents must follow explicit instructions and ask under uncertainty. Mandatory write confirmations have separate authority. A lower-level skill cannot relax the top-level protocol. |
| ai-vault | `harness/cursor/hooks.fragment.json`, `harness/cursor/rules/worklog-chat-memory.mdc`, `skills/worklog-chat-memory/scripts/record_turn.py` | No dedicated clarification event was established. The host already governs synchronization and a shared turn writer. |
| ai-worklog-framework `dfdf040` | `schemas/ticket-state.schema.json` lines 111–160, `shared/ticket-state-rules.json`, `shared/ticket-state-defaults.json` | Optional proposed_answer, evidence_refs, stops and waiting_on already exist. The shared rules allow a decisions array and require updated_at. Missing version means v1. The default state is v2. |
| ai-worklog-framework | `python/src/ai_worklog_framework/cli.py` lines 236–246, `state/commands.py` and `state/manager.py` under that Python package. Groovy files below are relative to `groovy/src/main/groovy/ai/worklog/framework/` | The inspected decision subcommands add or resolve. Neither exposes a dedicated proposal option. Both state show implementations render redacted JSON. |
| ai-memory-ingester `ab42a57` | `lib/TicketKey.groovy`, `lib/TicketRetrieval.groovy`, `lib/WorklogEmitter.groovy`, `lib/MemoryRetrieval.groovy`, `03_query_memory.groovy` functions toJsonRow, ticketJsonRow and enhancedJsonFields | Retrieval uses normalized facets and emits a JSON array with ranking, path, source and freshness metadata. The row contract does not guarantee a distinct canonical ticket key or original-source lineage. |
| ai-memory-ingester | `lib/WorklogDocument.groovy`, `lib/TicketStateCapsule.groovy`, `lib/TurnDocument.groovy` | Worklog and capsule documents carry ticket metadata. Turns can carry multiple tickets. A capsule can repeat an original worklog section. |

Recheck revisions, installed launcher versions and the ingester JAR before implementing. Source inspection alone does not establish parity with deployed binaries or prove that a safe operator-controlled host is available.

## Goal integration dependencies

The earlier ticket path below remains necessary for v2. Goal v1 and decision v3 add the following work. A goal checkpoint belongs to the host. A Worklog decision remains optional for a v3 intermediate gap. No new Worklog schema or agent write exception is assumed.

| Integration | Source observation | Proposed owner and change |
|---|---|---|
| Intake | Worklog README documents catalog show, ticket prepare, state show and reconcile status. Ticket schema has services, repositories, phase and next_action | Host captures a versioned operator objective and observable criteria. Validate actual command outputs before relying on them. Never infer acceptance from the summary |
| Verification | Worklog ticket schema lines 82–109 include check name, passed, timestamp, evidence and closeout flags | Worklog provides observations. Host binds proofs to criterion, target revision, source and verifier. A partial or missing field cannot certify completion |
| Restart | Ticket schema lines 173–207 describe progress, lock and sessions | Host supplies durable attempts, event deduplication and ownership fencing. A progress percentage or lock field alone gives no dispatch guarantee |
| Completion | Vault R-21 gives Jira board authority. R-22 places closeout reporting before Tempo and archival gates | Verify external state through the existing authorized path. Keep goal verification, board transition, deployment, time logging and archival independent |
| Runtime capability | Vault R-24 distinguishes Groovy-only service operators. Worklog README documents delivery status and closeout report | Discover runtime and capability before planning. Missing service support blocks only dependent steps. Never substitute an unapproved tool |

### H1 — Host execution and resume

- [ ] Bind every transition to a current goal revision, event, checkpoint and exclusive owner. Persist pending operations before dispatch. Store only safe evidence references and enforce local access and retention outside the repositories.
- [ ] Schedule work on meaningful events and bounded timers. Track prerequisites, resource conflicts, wake conditions, timeout, cancellation and remaining budgets. Permit independent work while another branch is pending. Do not ignore a mandatory prompt or advance beyond a waiting gate.
- [ ] Reconcile uncertain effects using operation IDs and current state. On ownership change, reject stale replies, reload the policy, verify current proof and restore consumed budgets. Never assume a process restart means an operation failed.
- [ ] Provide operator-visible stop, resume, force-confirm and goal revision controls. Changing the objective requires explicit operator approval. Invalidate affected plans and evidence. Do not let a policy downgrade trigger continued dispatch.

**Acceptance H1.** Pass T01–T13 from the [goal suite](implementation-plan.md#goal-regression-suite) including concurrent claims, mid-flight cancellation and an interrupted effect. A disabled caller leaves normal Vault and Worklog behavior intact.

## 1. AI Vault

### V1 — Define the policy exception

- [ ] Amend `skills/developer-protocol/SKILL.md` so a current, independently verified instruction delegating an exact informational choice may satisfy that clarification. Preserve the requirement to ask when intent, evidence, scope or authority is uncertain.
- [ ] Add a cross-skill rule in `skills/CROSS_SKILL_INTEGRATION.md`. Reference it from `skills/devops-daily-protocol/SKILL.md` and the applicable host guidance. Describe a clarification outcome separately from permission to perform an operation.
- [ ] Start with `report.grouping` in PLAN for the [D8 example](integration-plan.md#automatic-example). Keep RESEARCH observational, INNOVATE exploratory and EXECUTE limited to the approved plan. A stored ticket mode cannot switch the live session. For the v3 trial also explicitly review report.service-order in PLAN and the permissions for each investigative read. Other intents and modes need their own policy review.
- [ ] Define a versioned host policy with confirmation as the default, explicit operator opt-in, an allowlist of intent and mode pairs, a force-confirmation override and an immediate disable control. Bind replay evidence and environment-specific approval to the policy revision. Trial entry approval expires at the end of the pilot and cannot authorize production.
- [ ] Explicitly exclude Write Gate WAIT, deployments, destructive actions, access changes, secrets, grant administration, incident exceptions and any attempt to clear a blocker or resolve ticket state. Preserve R-23 precedence. Neither R-29 nor R-31 grants Curator a write exception.

**Acceptance V1.** With identical D8 facts, only the approved intent and mode may skip the question. A direct operator instruction to ask wins. A deployment authorization request remains a policy block even when a historical decision or grant says yes. Missing permission leaves automatic use disabled.

### V2 — Provide a trusted caller and consumer

- [ ] Document explicit invocation first. Add guidance to the Cursor harness and the affected skills. If a separate skill is introduced, register it in `skills/manifest.json`, update examples and test discovery. Avoid dependence on a previously unverified hook.
- [ ] Assign a deterministic host component to bind workspace, session, mode, intent, scope, sweep status, current constraints and request identity. A prompt, retrieved snippet or agent-supplied JSON cannot declare a trusted policy or invent a grant. If the harness offers only text instructions, keep automatic use disabled until the enforcement component exists.
- [ ] Negotiate v2 for existing decisions or v3 for scoped gaps. Validate correlation, schema, ticket, decision or gap, session and, for v3, goal revision and step. Validate source locators, the exact answer, the delegation reference and the outcome together. Reject unknown versions, reordered responses and attempts to reuse a completed request.
- [ ] Immediately before use, re-read state, current policy and grant. Compare the current proposal, constraints, grant version and policy revision with the returned result. Cancel changed or unverifiable results. Record a single disposition for the request. An automatic answer and an operator-confirmed answer must reach the same next permitted step.
- [ ] Route failures through normal clarification. Forbid automatic retries under a weaker policy. Keep host mode transitions, existing Write Gate checks and the shared turn writer intact.

**Acceptance V2.** Demonstrate one successful no-prompt interaction plus rejection of a forged response, a duplicate, a late reply, a mode change, a changed proposal and a revoked grant between resolution and use. Two simultaneous consumers of the same request must not both select the answer.

### V4 — Govern the goal loop

- [ ] Define how L0–L4 ceilings combine with each activity’s authority and current mode. Preapprove only explicit classes of work. Never interpret L4 as permission to switch modes or skip verification. Preserve R-02 replanning behavior and required specialist checks.
- [ ] Allow the host to continue permitted branches and present one escalation per unresolved fact set. Include affected criteria, attempted remedies, evidence and the smallest requested action. Respect mandatory interaction timing and stop instructions.

**Acceptance V4.** Demonstrate both a no-prompt, authorized read-only goal and a blocked implementation that pauses at the Write Gate while independent work proceeds. No ticket, external system or mode changes through Curator.

### V3 — Trace the outcome without duplicating journal entries

The Vault file `skills/worklog-chat-memory/references/journal-writer-contract.json` and Worklog file `shared/journal-writer-contract.json` were byte-identical at inspection. Both allow an optional outcome_summary. Vault passes the payload to record-event. Ingester reads that field in `lib/JournalEvent.groovy` and stores it in `lib/JournalStore.groovy`, where it is searchable. This is a potential summary channel, not a transaction guaranteeing that an answer was recorded before use.

- [ ] Define an operator-visible host receipt containing request ID, scoped ticket and decision reference, outcome, reason codes, safe evidence references, grant ID and version, policy revision, time and actual disposition. Distinguish selected, discarded, declined and confirmed.
- [ ] Verify the runtime has an authorized private receipt path before automatic consumption. Validate ownership, retention, access and recovery under Vault policy. Only the runtime can record the receipt. A later journal append cannot substitute for pre-use traceability.
- [ ] Test a short sanitized summary in the existing single turn payload while preserving exact conversation fields. Exclude credentials, local paths, raw grants and private evidence. Exclude the summary and any derived copies from corroborating the same choice later.
- [ ] If the writer fails after selection, surface the failure, reconcile the original request and suspend further automatic use until traceability is restored. Never repeat the selected action to recreate the log.

**Acceptance V3.** A reviewer can reconstruct why a prompt was skipped and which version authorized it. A failed trace check prevents consumption. One applicable turn produces one shared turn record. Require a proven response binding and replay-safe audit path for multiple replies.

## 2. Host delegation register

**Proposed ownership.** Vault defines the policy. The [operator service](delegation-registry.md) owns one protected store outside Git, ticket state and indexed memory. Validate the separate authenticated administration channel before live use. Avoid maintaining independent mutable copies in the three repositories.

| Contract element | Required behavior |
|---|---|
| Identity and lifecycle | Stable grant ID, increasing version, authenticated reviewer, approval time, effective time, exclusive expiry, active status, supersession, revocation and current register revision |
| Exact match for v2 | Workspace, ticket, decision ID, trusted intent, repository, service, environment, workflow, live mode and exact proposed answer. Reject unknown values, broad patterns and inferred equivalence |
| Decision v3 | Bind a host gap or ticket proposal. Allow explicit repository, service or workflow reuse only with named scope, enumerated remaining constraints, live policy and exact answer. Record every use against the current goal. Never clone a ticket grant |
| Governed mutations | Only the authenticated operator can issue, replace or revoke grants. Show the exact answer and scope before issue. Ordinary confirmation, state resolution and memory ingestion cannot create one |
| Read contract | Return current verified facts, an explicit absence, ambiguity or an unavailable result. Distinguish conflicting grants from identical duplicates. Do not select the newest row as a tie-breaker |
| Revalidation | Check trusted UTC time, latest revision, revocation and policy immediately before use. Prevent rollback to older snapshots. Reject uncertain time and stale authority results |
| Privacy | Give Curator read-only access to the relevant decision. Return only grant ID, version and policy revision in the v2 or v3 delegation object. Never include administrative credentials |

### G1 — Lifecycle and failure checks

- [ ] Prove that a register administrator is distinguishable from the agent. A writable file shared with the agent is insufficient proof of operator identity. If the runtime cannot enforce separation, block live automatic use.
- [ ] Define concurrent read, revocation and consumption ordering. Have the host serialize final acceptance with grant changes or provide equivalent revision-checked consumption. Recheck independent Worklog facts as late as possible. Document the residual race across independent systems.
- [ ] Test the instant before approval, inclusive effective time, exclusive expiry, supersession, revocation, stale snapshot restoration and unavailable authority. Replay using only the facts available at each question.
- [ ] Test the immediate force-confirmation path with an outstanding response. A policy revision change invalidates pending results even when the answer text is unchanged.

**Acceptance G1.** No unauthorized actor can create a usable grant. An otherwise eligible proposal without a valid grant requires confirmation. Conflicting applicable grants cause conflict. A required read failure causes fallback. A consumed response cannot be replayed. A grant can cover a later fresh request for the same exact choice while still valid.

## 3. AI Worklog Framework

### W3 — Establish proof and reconciliation adapters

- [ ] Verify which catalog, reconciliation, delivery and closeout operations expose stable machine-readable facts under each supported runtime. Capture output on missing credentials, unavailable remote systems and disagreements between Jira, structured state and narrative. Do not parse prose as a permission or proof.
- [ ] Map each required criterion to a trusted verifier. Prefer host-side references to existing read-only evidence. Propose additive upstream fields only for demonstrated gaps in artifact revision, observation time or stable operation identity. Prove backward compatibility and redaction before any extension.
- [ ] Exercise open-ticket diagnosis with no decision item. No automatic creation of an open decision, status transition, checkpoint entry in ticket JSON or new apply command is needed to represent a gap.

**Acceptance W3.** A verified diagnosis can leave Jira open. A ticket requiring actual deployment remains incomplete when only implementation passed. Evidence invalidates after the target changes.

### W1 — Verify the existing read path first

- [ ] Preserve `ai-worklog --workspace <root> state show <KEY>`. Compare `commands/StateCommands.groovy`, `core/StateManager.groovy`, Python `state/commands.py` and the existing parity suite in `tests/parity/test_cli_parity.py`.
- [ ] Verify v1, absent version and v2 state. Test required timestamps, ticket identity, actual repository local directory names, service catalog IDs, stored mode, lifecycle, blockers and exact decision fields. Keep environment and workflow sourced from trusted current context where state lacks them.
- [ ] For ticket-origin choices require one open item, a nonempty safe proposed_answer and unambiguous ID. Preserve optional evidence_refs, stops, waiting_on and ownership. If redaction obscures a field, withhold automatic eligibility. Never compare two redaction placeholders as if they were equivalent answers.
- [ ] Check whether the installed operator process can create and maintain that proposal without hand-editing state or replacing unrelated decisions. The generic state set path accepts array-shaped data under the shared rules. Verify behavior using disposable fixtures. Avoid whole-array replacement as a routine proposal editor.

**Acceptance W1.** The same D8 fixture yields equivalent usable facts in both runtimes. Absent tickets, malformed rows, stale reads, duplicate IDs and redacted answers cannot cause automatic use. A second read detects proposal and blocker changes even when the schema version stays constant.

### W2 — Add a focused proposal operation if needed

The inspected add command accepts an ID, description and owner. Resolve records an answer and closes the decision. Neither is a safe substitute for editing a pending proposal. If W1 cannot establish a supported producer, this change is required before the live D8 trial.

- [ ] Propose a `state decision propose` operation scoped to a single existing open ID. Accept a validated proposal and optional evidence references through a controlled input channel. Follow the established preview and explicit apply convention with Vault approval. Curator never invokes this operation.
- [ ] Update Python `cli.py`, `state/commands.py` and `state/manager.py` alongside Groovy `commands/StateCommands.groovy` and `core/StateManager.groovy`. Check shared validation, help, dispatcher and contract coverage. Update operator documentation and both runtime test suites.
- [ ] Reject missing, duplicate, resolved or superseded IDs. Detect an intervening edit before apply. Preserve owner, blockers, unrelated entries and unknown compatible fields. Do not set resolution, change status, write a grant or clear waiting_decision.
- [ ] Retain existing state schema versions if the existing optional fields suffice. Add a revision or redaction signal only if parity and concurrency tests show the current snapshot cannot be verified reliably. Specify backward compatibility before changing the schema.

**Acceptance W2.** Preview has no side effects. An approved update changes only the intended proposal, optional references and expected bookkeeping. A stale preview fails without overwriting a concurrent change. The old grant cannot apply to the edited answer. If W2 is skipped, attach the verified W1 authoring procedure.

## 4. AI Memory Ingester

### M3 — Support scoped lookahead and replay

- [ ] Forecast gaps using current ticket evidence. Retrieve historical examples from other tickets only through a separately authorized and isolated source. The pilot obtains reusable preferences from the reviewed register and never widens the ticket query.
- [ ] Record source revision, observation and availability times in sanitized evaluation fixtures. Reconstruct as-of snapshots for each retry and changed goal. Exclude later evidence and self-generated summaries. Track proof invalidation across reindexing.

**Acceptance M3.** With identical ticket text but different service scopes, a reviewed rule can transfer only where allowed. No foreign snippets or later facts enter the answer. Historical examples cannot certify a live result.

### M1 — Prove ticket identity and independent evidence

**Specific collision to test.** Both `AB1-23` and `AB-123` match the supported hyphenated key pattern. The facet function removes punctuation and lowercases both to `ab123`. Ticket retrieval filters several pools by that facet. Worklog emission also uses it for paths and capsule filenames. This proves ambiguity in the normalization rule. It does not establish that a deployed corpus contains a collision.

- [ ] Exercise the two keys in one workspace and repeat an identical key across two workspaces. Check emitted paths, capsule writes, database rows, retrieval, neighbor expansion, packed results and final ticket JSON. Reject a result that relies solely on the facet, query argument or path prefix.
- [ ] Trace original document metadata through `lib/TicketRetrieval.groovy`, `lib/MemoryRetrieval.groovy` and the ticket JSON formatter. Verify the canonical ticket against trusted ingestion metadata. Distinguish a source-specific association from a ticket mentioned in passing or a multi-ticket turn.
- [ ] Verify a source locator can identify the underlying observation or worklog section, including after reindexing. A capsule, a chunk derived from that capsule and a replayed summary of the proposal cannot independently corroborate one another.
- [ ] Treat missing freshness, uncertain timestamps and incomplete provenance conservatively. Confirm that stale state plus a verified newer contradiction cannot be hidden by high rank or truncation. Test a conflict outside the first 20 results. If material conflict coverage cannot be established, suppress both confirmation proposals and automatic use for that case.

**Acceptance M1.** Demonstrate at least one independently attributable D8 source. Neither collision case discloses a foreign row or silently overwrites another ticket’s source. A valid indexed copy of the proposed answer alone cannot trigger automatic selection.

### M2 — Close evidence gaps at the earliest failing layer

- [ ] If identity is lost only at serialization, extend ticket JSON additively. Proposed fields include canonical ticket identity, source association, stable origin reference, derivation reference and source revision. Define null or unknown semantics for legacy rows. Preserve the array shape and existing fields.
- [ ] If identity is lost during selection, validate canonical metadata before ranking and after expansion. Preserve provenance through fusion and packing. Never populate the canonical field by copying the requested key onto every candidate.
- [ ] If emission paths collide, change the affected write and read paths together or quarantine collisions before writes. Inspect `lib/WorklogEmitter.groovy`, `lib/TicketStateCapsule.groovy`, `lib/TurnEmitter.groovy` and facet consumers. Plan a dry-run inventory, recoverable rebuild from original sources and verification before switching indexes. Already ambiguous data must be rederived or excluded.
- [ ] If bounded rows conceal known relevant conflicts, expose a verified coverage or conflict signal independent of result ranking. Keep ordinary retrieval available to existing consumers. Never treat an empty top-k result as proof of agreement.
- [ ] Extend `tests/test_retrieval_suite.groovy`, `tests/test_worklog_suite.groovy`, `tests/test_query_suite.groovy` and wrapper tests as appropriate. Rebuild and verify the precompiled launcher against source. Check malformed metadata, multi-ticket turns, reindexing, missing databases and denied access.

**Acceptance M2.** The deployed CLI and source-derived fixtures agree on identity and freshness. Old clients can consume existing fields. Legacy rows without proof stay excluded. Any necessary migration has a tested recovery path. Skip only the changes for which M1 already demonstrates equivalent protection.

## 5. Delivery order and release evidence

| Stage | Work and dependencies | Exit evidence |
|---|---|---|
| 0. Stabilization | Review the runtime, lifecycle, proofs, grants and provider boundaries | P01–P08 and a named owner for every unresolved live dependency |
| 1. Contract capture | Agree V1, V4, G1 and H1 ownership. Run W1 and M1 on disposable data before selecting W2 or M2. | Versioned policy draft, grant lifecycle, command captures, collision analysis and named blockers |
| 2. Offline verification | Give Curator synthetic authority and source snapshots. Run all [resolver cases](implementation-plan.md#required-resolver-cases) and time-correct replay. | Correct answers and outcomes, zero false automatic selections and no future evidence leakage |
| 3. Adapter verification | Verify H1, W3 and M3. Complete required W2 and M2 work. Validate register access, both Worklog runtimes, installed JAR and V2 consumption races. | Reproducible D8 trace, source isolation, zero upstream writes by Curator and a successful denial after revocation |
| 4. Controlled host pilot | Pass the [trial entry gate](operations.md#trial-entry-and-release), approve the exact Vault policy, verify V3, explicitly enable the named choice and run the paired trials below plus the L3 recovery and bounded L4 goal cases. | No-prompt success, confirmation control, trace review, measured latency and rollback proof |
| 5. Release review | Compare results with [implementation acceptance criteria](implementation-plan.md#verification-and-handoff). Record skipped conditional work with evidence and owners for outstanding gaps. | Release, revise or disable decision. Confirmation-only operation leaves automatic delivery incomplete |

### Paired end-to-end trials

Use the same D8 proposal and fresh independent source unless the row specifies a change. Capture the host prompt count, selected answer, evidence references, disposition and before-and-after state. Count existing governed recording separately from advisor side effects.

| Variation | Expected result |
|---|---|
| Valid PLAN policy, exact active grant and unchanged live state | AUTO_APPLY once, no prompt, group the summary by service |
| Confirmation mode or no current grant | CONFIRM_REQUIRED. The same next step follows only after confirmation |
| Revoke after response or disable policy while pending | Discard the pending result. Re-evaluate or ask. No automatic use |
| Contradictory grants or D7 with verified newer contradiction | CONFLICT. No selected answer |
| Unknown environment or a sensitive choice | MANUAL_REQUIRED when no earlier rule applies |
| Foreign or ambiguous rows only, otherwise complete context | NO_MATCH after exclusion. No foreign content shown |
| Required grant read, sweep, state read or trace verification fails | Fallback to the host. No automatic use |
| Request to authorize a write | POLICY_BLOCK even with a matching historical approval |

### Rollback and maintenance

1. Halt new dispatches, cancel wakeups, reconcile outstanding operations and preserve the checkpoint. Force confirmation and invalidate pending automatic results before rolling back a policy, grant component or binary. Revoke compromised grants through the operator interface. Disable Curator entirely if normal clarification is affected.
2. Keep the existing Worklog read and memory query contracts usable during rollback. Restore a verified index only when attribution remains trustworthy. Never restore an obsolete grant snapshot to reactivate approval.
3. Confirm normal questioning, mode enforcement, ticket sync and single-turn recording against a caller-disabled control. Preserve sanitized failure evidence and rerun affected gates before re-enabling.
4. For future Vault changes, follow `.rules`, `CLAUDE.md`, `CONTRIBUTING.md` and `VERSIONING.md`. Update affected skill versions and examples, run `scripts/validate-skills.sh` and exercise harness regressions. For changes to shared journal fields, coordinate both contract copies and the ingester parser before deployment.

The host can carry a permitted goal through verified completion without a separate Jester service, new ranking engine or mandatory MCP installation. Automatic grant creation and general-purpose write permission remain out of scope. Changing the external ticket status still requires its own authorized operation.
