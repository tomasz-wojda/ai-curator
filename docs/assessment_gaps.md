# AI Curator gap assessment

**v0.7.1 • documentation review and verification backlog**

The [integration plan](integration-plan.md) addresses the earlier ambiguity about system ownership. The pilot now has a proposed goal loop, a scoped decision path and a legacy ticket path. Its main unresolved risks are evidence attribution, consistency between live and indexed state, and runtime compatibility.

The original gap review, qualitative maturity estimates and proposed file tree remain in Git at `3098fd9` under `docs/assessment_gaps.md`. The table below tracks the findings against the current scope. Design decisions do not constitute passing tests.

## Acceptance corrections

The [v0.7 review](phase-0-acceptance-v0.7.md) recorded four design passes, two failures and two blocked gates. These are proposed corrections. Reassess P02, P05, P07 and P08, then repeat any affected passing checks. No finding is closed by editing this register.

| Finding | v0.7.1 decision | Owner and expected evidence |
|---|---|---|
| V1 | [Origin-specific response validation](specification.md#candidate-validation-by-origin) and manual handling without full coverage | Resolver owner, R06–R09, S03–S04 and T04 |
| V2 | [Draft intents and results](execution-semantics.md#discovery-accounting) debit before access and survive restart | Runtime owner, I1, I2 and S13 |
| V3 | [Guarded restoration](goal-lifecycle.md#durable-lifecycle), retained charges and quarantined unknown release | Runtime and registry owners, S14–S16, Q6 |
| V4 | [Stable response identity](pilot-contract.md#turn-identity-and-recovery) with separate audit reconciliation | Vault writer and Ingester owners, S19 replay |
| V5 | [Governed response order](pilot-contract.md#governed-response-sequence) and recurring permission checks | Vault and bridge owners, S11, S16, S19 |
| V6 | [Required manifest](pilot-contract.md#source-manifest), K12 and K13, revised verification reserve | Pilot and verifier owners, S06–S07, S13 |

## Phase 0 disposition

The [v0.6 review](phase-0-review.md) assessed two gates as passing on paper, three as failed and three as blocked. These proposed resolutions require another review. No live result or operator approval is implied.

| Finding | v0.7 contract decision | Required evidence |
|---|---|---|
| F1 | [Draft before active goal](specification.md#admission-and-compatibility) with explicit negotiation | P05, S13 |
| F2 | [Commit protocol](execution-semantics.md#commit-and-race-rules) with durable observations and guarded state exits | P02, P05, S09, S14 |
| F3 | [Finalization](delegation-registry.md#consumption-protocol) serializes revocation and consumption | P02–P03, S10, S15 |
| F4 | [Costed pilot](pilot-contract.md#call-budget) with independent report readback | P07–P08, S06–S07, S19 |
| F5 | [PLAN allowlist](pilot-contract.md#plan-and-turn-policy) or explicit block | P01, P06, S11 |
| F6 | Cursor owns turns. CLI remains operational only | P01, P08, S16, S19 |
| F7 | Strict original Worklog state and exit classification | P02, P08, S08, S17 |
| F8 | [Read-only source health](pilot-contract.md#source-integrity) distinguishes required outages from absence | P08, S01–S03, S18 |
| F9 | [Operation controls](implementation-plan.md#operation-fault-controls) and separate entry and release records | P04, Q1–Q6, S20 |

## v0.5 finding disposition

The [verbatim assessment](assessment_gaps_v0.5.md) is the baseline. Each row has a proposed design response. **All acceptance evidence is pending.** P01–P08 are [Phase 0 criteria](implementation-plan.md#phase-0--architecture-and-contract-stabilization). S01–S20 are [stabilization tests](implementation-plan.md#stabilization-regression-cases). Do not close upstream defects on the strength of this table.

| Finding | v0.6 disposition | Remaining gate |
|---|---|---|
| P0-01 Host undefined | [Local CLI runtime](runtime-architecture.md) owns scheduling, wakeups and recovery | P01, S09 and live adapter probe |
| P0-02 Mode conflict | [Vault rules](upstream-changes.md#vault-policy-and-host-controls) remain authoritative. Explicit PLAN setup precedes the fixture | P06, S11 and approved Vault policy |
| P0-03 No registry | [Separate operator service](delegation-registry.md) with scoped grants and serialized consumption | P03, S04, S10 and identity isolation |
| P0-04 Goal derivation | [Intake ledger](goal-lifecycle.md#intake) distinguishes requirements from technical prerequisites | P05 and ambiguous-ticket walkthrough |
| P0-05 Event and checkpoint model | [Versioned records](execution-semantics.md) define events, state, deltas and ownership | P05, S09 and executable schema tests in implementation |
| P0-06 State overlap | [Single-writer matrix](runtime-architecture.md#state-ownership) defines projections and conflict handling | P02 and Worklog parity |
| P0-07 Uncertain external effects | [Operation lifecycle](execution-semantics.md#operation-lifecycle) separates dispatch, reconciliation and proof | P04, T08 and S09 |
| P0-08 Freshness propagation | [Regression definition](ai-memory-ingestion-assessment.md#v071-release-blockers) covers fresh chunk under stale capsule | S01 and deployed JAR verification |
| P0-09 Facet collision | [Canonical identity checks](evidence-model.md#mandatory-retrieval-safeguards) before emission and consumption | S02 and rebuild proof |
| P0-10 Evidence independence | [Source lineage](evidence-model.md#evidence-contract) groups derivatives under common roots | S03 and independent verifier evidence |
| P1-01 Retrieval window | Separate authoritative coverage from ranking | S03 with contradiction at rank 21 |
| P1-02 Human-readable reports | [Structured source or additive JSON](upstream-changes.md#worklog-compatibility) | W3 and fixture parity |
| P1-03 Provider gaps | [Capability inventory](capability-catalog.md) with declared unverified providers | P08 and read-only probes |
| P1-04 Proposal authoring | W1 proves the producer or W2 supplies a focused governed operation | Ticket-origin D8 trial |
| P1-05 Sync churn | [Revision comparison](runtime-architecture.md#revision-comparison) and bounded refresh | S08 |
| 6.1 Confirmation-only access | Separate discovery, inspection and consumption | S04 |
| 6.2 L4 mode assumption | Explicit session precondition and negative RESEARCH control | S11 |
| 6.3 Final verification budget | [Separate finite pools](execution-semantics.md#budgets) and reserved final reads | S06 |
| 6.4 Changed dependencies | [Transitive proof invalidation](evidence-model.md#proof-invalidation) | S07 |
| 6.5 Mixed outcomes and states | [Lifecycle](goal-lifecycle.md#durable-lifecycle) separates branch, goal and worker status | P05 and T09 |
| 6.6 Technical discretion | [Seven categories](design.md#resolve-the-type-of-gap-first) and plan-bound choices | S05 |
| 7 Context acquisition | [Source strategy](capability-catalog.md#context-acquisition) with lookup bounds | Test inaccessible sources and exhausted budget |
| 8 Learning | [Feedback only](operations.md#observability-and-feedback), separate human review | S12 |
| 9 Operational specifications | [Seven consolidated reference documents](README.md#architecture-stabilization) | P01–P08 and migration rehearsal |
| 10 Roadmap | Phase 0 before implementation | Review each contract before coding |
| 11 Runtime direction | Local supervisor, stateless resolver and tested adapters | P01, C6 and D6 |
| 12 Verdict | Fixture discovery can start. Live operation remains blocked | [Release gates](operations.md#evaluation) and E5 |

## Goal readiness gaps

| Priority | Missing proof | Required evidence before rollout |
|---|---|---|
| P0 | A durable owner can resume safely | A crash after dispatch, duplicate event and stale worker cannot cause a second effect |
| P0 | Scope changes and authority loss stop dependent work | Cancelled runs, revised goals, revoked rules and mismatched services reject stale transitions |
| P0 | Completion is independently verifiable | A wrong revision, stale check, uncertain operation or missing required delivery keeps the goal open |
| P0 | Intermediate choices do not require artificial ticket entries | Demonstrate a legitimate decision v3 choice and a denied cross-ticket reuse with no foreign evidence |
| P1 | Recovery actually reduces waiting | Compare retry limits, independent progress, escalations and wait times with a manual baseline |
| P1 | Host-specific capabilities are known | Capture trusted policy, checkpoint and verifier support per host and runtime. Keep unsupported combinations disabled |

These checks supplement the earlier ticket-level findings. See the [goal regression suite](implementation-plan.md#goal-regression-suite).

## P0 findings

| Original concern | Current design decision | Evidence still needed |
|---|---|---|
| Decision persistence | Worklog owns ticket decisions. An operator-controlled register owns narrow grants independently of ticket state | Compare both state runtimes and verify no state writes |
| Applicability | One workspace, ticket and decision. Require scope support for proposals | Isolate identical ticket keys across workspaces and test missing scope |
| Risk classification | Only reversible informational choices qualify for confirmation. Sensitive choices stay manual | Exercise production, permission, destructive and ambiguous questions |
| Conflict resolution | [Ordered outcomes](specification.md#resolution-order) handle competing signals and changed state | Test duplicate IDs, stale contradictions and failed rechecks |
| Retrieval ownership | Use the ingester ticket CLI. The v0.2 Jester dependency is retired from the pilot | Verify deployed JAR, ticket association and citation fidelity |
| Worklog integration | Read state show. Vault governs mode, write approval and sync exceptions | Confirm no duplicate recording or gate bypass in a host session |
| Trust | Verify provenance and reject untrusted instructions. Resolved history grants no permission | Test forged approval text, foreign sources and redaction |
| Automation | An eligible answer may bypass a question only under explicit delegation | Verify live Vault policy, operator opt-in, grant authenticity, race handling and zero false selections |

## P1 findings

| Area | Remaining work before rollout |
|---|---|
| Schemas and errors | Capture real redacted v1 and v2 examples. Verify missing version, required timestamps, optional decision fields and unsupported versions |
| Host integration | Test explicit invocation and source attribution under each Vault mode. Check native Windows and Bash path mapping where applicable |
| Reliability | Establish process timeout and output limits from disposable runs. Check interrupted reads and malformed output |
| Privacy and audit | Verify only safe locators reach the operator. Inspect host retention and ensure raw snippets do not enter diagnostics |
| Evaluation | Label synthetic cases and measure unsupported proposals, corrections, citation accuracy and latency. Agree on operational thresholds before wider use |

## Earlier inconsistencies

- The [request example](integration-plan.md#version-2-request-and-response) includes correlation, repository, environment and workflow. An unknown environment is explicit.
- Worklog owns open, resolved and superseded decisions. The pilot introduces no additional lifecycle states or approval flags in Worklog.
- Ingestion, retrieval and ranking remain with ai-memory-ingester. The [source review](ai-memory-ingestion-assessment.md) distinguishes available code from untested runtime behavior.
- No configuration can weaken a mandatory policy. The host invokes Curator on an authorized goal event or an explicit question. The initial release includes automatic resolution. Current Vault permission and the trusted grant interface remain unverified.

## Delivery decisions

Follow the [staged plan](integration-plan.md#delivery-and-acceptance). Start with contract capture, then test the resolver offline, verify the live read path and pilot the host interaction. Any unauthorized action, cross-workspace disclosure or untraceable recommendation blocks expansion. Disable the caller integration if observed.

A live automatic trial is blocked until the host can verify a permitted intent and mode, authenticated grant source, immediate revocation, traceability and time-correct replay. A successful confirmation-only pilot cannot close this gap. See [Phase 4](implementation-plan.md#phase-4--pilot-with-vault).

Explicitly scoped cross-ticket rules are included. Inferred learning, unrestricted global reuse and MCP registration remain separate proposals. Revisit the [deferred design](design.md#deferred-design) before adding them. No implementation or upstream changes are part of this documentation revision.
