# AI Curator v0.5 — Pre-implementation readiness assessment

## 1. Executive conclusion

**AI Curator v0.5 is ready for foundational engineering and offline development, but it is not yet ready for live autonomous integration.**

The architectural direction is sound. The remaining problems concern how the proposed capabilities will actually operate within your existing ecosystem.

The most significant finding is that **the host has become a critical architectural component without a sufficiently defined implementation owner, runtime contract or deployment model.**

Several capabilities required to achieve your original vision currently depend on that undefined component.

I reviewed the current documentation against the following repository revisions.

| Repository | Revision | Assessment |
|---|---|---|
| AI Curator | `a6c28f4` | Proposed v0.5 architecture |
| AI Vault | `8ba9b3e` | Governance changes required |
| AI Worklog Framework | `dfdf040` | Reusable foundation with integration gaps |
| AI Memory Ingester | `ab42a57` | Reusable retrieval engine with evidence integrity gaps |

The assessment covers documentation, source code, schemas, command contracts and existing test definitions. Runtime compatibility and end-to-end execution remain unverified.

---

# 2. Architectural readiness

The following scores are qualitative engineering assessments based on documentation and source inspection.

| Area | Readiness | Status |
|---|---:|---|
| Product vision | 95% | 🟢 Strong |
| Architectural responsibility boundaries | 85% | 🟢 Strong |
| Decision resolution | 85% | 🟢 Strong |
| Goal-oriented specification | 80% | 🟢 Strong |
| Implementation roadmap | 80% | 🟢 Strong |
| Governance compatibility | 55% | 🟠 Partial |
| Worklog integration | 70% | 🟠 Partial |
| Memory integration | 65% | 🟠 Partial |
| Delegation and reusable decisions | 45% | 🔴 Blocking |
| Host runtime architecture | 30% | 🔴 Blocking |
| Durable execution and recovery | 40% | 🔴 Blocking |
| Completion verification | 50% | 🟠 Partial |
| Operational deployment | 25% | 🔴 Blocking |

The project is considerably more mature than v0.2. However, the transition from answering clarification questions to pursuing complete workloads introduces a substantially larger engineering problem.

---

# 3. P0 — Critical architectural blockers

## P0-01. The host remains undefined

**Severity: Critical**

**Affected repositories:** AI Curator, AI Vault, AI Worklog Framework.

The current architecture assigns the host responsibility for:

- Goal intake.
- Trusted session identity.
- Workspace binding.
- Policy enforcement.
- Delegation validation.
- Checkpoint persistence.
- Event consumption.
- Agent dispatch.
- Recovery scheduling.
- Cancellation.
- Execution authorization checks.
- Completion verification.
- Audit recording.

This is effectively a workload orchestration runtime.

The current documentation does not establish which executable component implements these responsibilities.

Relevant documentation:

- [Architecture — Goal loop](C:/workspace/ai-curator/docs/architecture.md#goal-loop)
- [Specification — Goal contract](C:/workspace/ai-curator/docs/specification.md#goal-contract)
- [Upstream changes — Host execution and resume](C:/workspace/ai-curator/docs/upstream-changes.md#h1--host-execution-and-resume)

### Why this matters

Cursor, Claude Code and Codex are different execution environments. The current design assumes they can provide equivalent orchestration capabilities.

That assumption has not been demonstrated.

For example, Curator may return:

```json
{
  "outcome": "WAIT",
  "next_wake_at": "2030-01-01T10:15:00Z"
}
```

Who wakes the workload at that time?

Who starts or resumes the appropriate agent?

Who handles the situation where the IDE has been closed?

Who detects that a worker has crashed?

These are essential requirements for L4 autonomy.

### Recommendation

Introduce a concrete **AI Curator Runtime** within the `ai-curator` repository, with the semantic resolver remaining independently testable and read-only.

```mermaid
flowchart TD
    O[Operator] --> R[AI Curator Runtime]

    R --> G[Goal Manager]
    R --> S[Workload Scheduler]
    R --> P[Policy Evaluator]
    R --> C[Checkpoint Manager]
    R --> E[Evidence Verifier]
    R --> D[Decision Resolver]

    D --> M[AI Memory Ingester]
    G --> W[AI Worklog Framework]
    P --> V[AI Vault]

    S --> A[Agent Adapter]

    A --> CU[Cursor]
    A --> CL[Claude Code]
    A --> CO[Codex]
    A --> OT[Other supported agents]

    CU --> R
    CL --> R
    CO --> R
    OT --> R
```

The runtime would own orchestration. The resolver would evaluate decisions and recommend transitions. The agent would continue to perform the actual engineering work.

This is my recommended architectural direction. It has not yet been established in the current specification.

---

## P0-02. AI Vault governance conflicts with goal-directed autonomy

**Severity: Critical**

**Affected repository:** AI Vault.

The current Vault governance explicitly requires:

- Starting in RESEARCH.
- Explicit operator-controlled mode transitions.
- Asking clarification questions when uncertain.
- Avoiding independent decisions.
- Returning to PLAN when execution deviates from an approved plan.

Source evidence:

- [Developer protocol](C:/repos/ai-vault/skills/developer-protocol/SKILL.md#L12)
- [Clarification requirements](C:/repos/ai-vault/skills/developer-protocol/SKILL.md#L60)
- [Cross-skill integration R-01 and R-02](C:/repos/ai-vault/skills/CROSS_SKILL_INTEGRATION.md#L74)
- [Write Gate rules](C:/repos/ai-vault/skills/CROSS_SKILL_INTEGRATION.md#L81)

### Current incompatibility

Consider a typical workload.

```mermaid
flowchart TD
    A[Assign ticket] --> B[RESEARCH]
    B --> C{Explicit mode transition?}
    C -->|No| X[Operator interruption]
    C -->|Yes| D[INNOVATE]
    D --> E{Explicit mode transition?}
    E -->|No| X
    E -->|Yes| F[PLAN]
    F --> G{Execution authorized?}
    G -->|No| X
    G -->|Yes| H[EXECUTE]
    H --> I{Unexpected failure?}
    I -->|Yes| F
    I -->|No| J[Verification]
```

Even with perfect automatic decision resolution, the agent can still stop repeatedly because of mode-transition requirements.

The existing `R-32` incident pipeline establishes a precedent for controlled automatic transitions, but its applicability is limited to the incident workflow.

### Required change

Define a workload-level autonomy policy in AI Vault.

Illustrative example:

```yaml
goal_execution:
  enabled: true
  autonomy_level: L3

  mode_transitions:
    research_to_innovate: delegated
    innovate_to_plan: delegated
    plan_to_execute: explicit_authorization

  recovery:
    retry_read_only_operations: true
    replan_within_scope: true
    expand_approved_scope: false

  decisions:
    apply_verified_delegations: true
    resolve_factual_questions: true

  execution:
    preserve_write_gate: true
    preserve_production_approval: true
```

Vault must define precisely which transitions and recovery activities can occur under an existing workload authorization.

**Automatic mode transitions and automatic execution authorization must remain independently governed.**

---

## P0-03. No concrete delegation registry exists

**Severity: Critical**

**Affected repositories:** AI Curator, AI Vault, AI Worklog Framework.

The v0.5 specification requires a trusted registry supporting:

- Operator identity.
- Explicit approval.
- Versioned grants.
- Scope matching.
- Effective dates.
- Expiration.
- Revocation.
- Supersession.
- Cross-ticket reuse.

I found no existing subsystem in the inspected repositories that demonstrably satisfies this complete contract.

The Worklog Framework supports ticket decisions. Memory Ingester supports historical evidence. Vault defines behavioral rules.

None currently provides a verified reusable delegation service.

### Remaining design decisions

| Question | Current status |
|---|---|
| Where are grants stored? | Undefined |
| Which executable administers grants? | Undefined |
| How is operator identity verified? | Undefined |
| How is agent modification prevented? | Undefined |
| How are concurrent updates handled? | Undefined |
| How are grants backed up and restored? | Undefined |
| How are obsolete grants prevented from returning? | Undefined |
| How is a reusable preference approved? | Partially specified |

### Recommendation

Establish a dedicated delegation subsystem with one authoritative store.

A proposed runtime workspace layout could be:

```text
<workspace>/
└── .ai-worklog/
    └── curator/
        ├── configuration/
        ├── goals/
        ├── checkpoints/
        ├── delegations/
        ├── evidence/
        ├── receipts/
        └── evaluations/
```

The precise persistence technology remains an open decision.

A directory or SQLite database alone does not establish an authorization boundary. The register must have an appropriate operator-controlled access mechanism.

A separate design document is warranted before implementing automatic delegation.

---

## P0-04. Goal creation and interpretation are underspecified

**Severity: Critical**

The current specification defines a comprehensive goal contract, but assumes a sufficiently structured goal already exists.

Your normal interaction will probably look more like:

> Pick up KD-6999 and resolve it.

The agent must transform that instruction into a goal.

### Missing process

```mermaid
flowchart TD
    A[Operator assigns ticket] --> B[Read Jira ticket]
    B --> C[Read Worklog state]
    C --> D[Inspect acceptance criteria]
    D --> E[Retrieve historical context]
    E --> F[Identify affected systems]
    F --> G[Derive proposed goal]
    G --> H{Objective sufficiently clear?}
    H -->|Yes| I[Activate goal]
    H -->|No| J[Resolve missing information]
    J --> K{Still ambiguous?}
    K -->|No| I
    K -->|Yes| L[Ask focused clarification]
```

The outstanding questions include:

- How is the objective derived from Jira?
- What happens when a ticket has no acceptance criteria?
- Which requirements may be inferred?
- Which requirements are mandatory?
- Who determines whether deployment is included?
- How are conflicting Jira and Worklog requirements reconciled?
- Can an existing ticket be resumed without a previously created Curator goal?
- How are scope changes detected during execution?

### Recommendation

Introduce a **Goal Intake and Normalization** specification.

It should distinguish:

1. Explicit operator objectives.
2. Ticket-defined requirements.
3. Repository-defined engineering requirements.
4. Organizational governance requirements.
5. Derived technical prerequisites.
6. Optional improvements.

Derived prerequisites must remain distinguishable from operator-approved business acceptance criteria.

Otherwise, Curator risks completing the wrong goal successfully.

---

## P0-05. The goal contract lacks a complete event and checkpoint model

**Severity: Critical**

The current specification defines goal inputs, outputs and transitions well at a conceptual level.

However, several implementation-critical objects remain described primarily in prose.

| Object | Missing definition |
|---|---|
| Goal event | Complete event types and payload schemas |
| Checkpoint | Canonical storage schema and lifecycle |
| Step | Executable identity, preconditions and result contract |
| Dependency | Relationship types and invalidation behavior |
| Operation | Idempotency and reconciliation identity |
| Retry | Backoff and failure classification |
| Lease | Ownership, expiry and fencing |
| Evidence | Provenance, integrity and retention model |
| Escalation | Response correlation and resolution |
| Cancellation | Outstanding-operation behavior |
| Resume | Compatibility and migration rules |

For example, the specification references:

```json
{
  "checkpoint_delta": {
    "pending_step": "S1"
  }
}
```

But does not define the complete checkpoint structure against which that delta is applied.

### Recommendation

Define versioned contracts before implementing persistence.

```text
docs/contracts/
├── goal.schema.json
├── goal-event.schema.json
├── goal-transition.schema.json
├── checkpoint.schema.json
├── step.schema.json
├── step-result.schema.json
├── operation.schema.json
├── decision-request.schema.json
├── decision-response.schema.json
├── delegation.schema.json
├── evidence.schema.json
├── escalation.schema.json
└── completion.schema.json
```

The underlying semantics should be finalized before generating these schemas during implementation.

---

## P0-06. Workload state ownership overlaps between Curator and Worklog

**Severity: Critical**

The Worklog Framework already maintains:

- Lifecycle.
- Phase.
- Investigation.
- Implementation.
- Verification.
- Delivery status.
- Progress.
- Blockers.
- Decisions.
- Next action.
- Locks.
- Sessions.

Source:

[Worklog ticket-state schema](C:/repos/ai-worklog-framework/schemas/ticket-state.schema.json)

Curator proposes:

- Goal lifecycle.
- Step graph.
- Progress tracking.
- Pending operations.
- Blocked branches.
- Execution ownership.
- Checkpoints.
- Verification state.
- Resume state.

These are closely related concepts.

### Potential conflicts

| Worklog | Curator | Risk |
|---|---|---|
| `next_action` | Selected next step | Two different next actions |
| `lifecycle` | Goal status | Contradictory status |
| `progress` | Criterion completion | Different progress percentages |
| `blockers` | Blocked dependencies | Duplicate blocker records |
| `lock` | Runtime lease | Competing ownership mechanisms |
| `sessions` | Active worker | Conflicting session identity |
| `verification` | Criterion proof | Different completion assessments |

### Recommendation

Define a formal state ownership and reconciliation matrix.

| State | Recommended authoritative owner |
|---|---|
| Jira board state | Jira |
| Ticket operational lifecycle | Worklog Framework |
| Workload objective | Curator Runtime |
| Execution step graph | Curator Runtime |
| Recorded ticket decisions | Worklog Framework |
| Reusable decision grants | Delegation Registry |
| Historical evidence | Memory Ingester |
| Runtime execution ownership | Curator Runtime |
| External operation result | Target system |
| Goal completion assessment | Curator verification subsystem |

There should be one authoritative writer for each state dimension.

Worklog can receive a governed projection of Curator progress without becoming a second editable orchestration engine.

---

## P0-07. Recovery needs stronger execution guarantees

**Severity: Critical**

The current documentation handles interrupted operations conceptually, but omits important transactional behavior.

Consider:

1. The agent submits a Jenkins build.
2. Jenkins accepts the build.
3. The network connection fails.
4. Curator receives no response.
5. The runtime restarts.
6. The checkpoint still shows a pending build.

The runtime must determine whether the build already exists before considering another submission.

The Worklog Framework provides useful reconciliation capabilities:

- [ReconciliationCommands.groovy](C:/repos/ai-worklog-framework/groovy/src/main/groovy/ai/worklog/framework/commands/ReconciliationCommands.groovy)
- [ReconciliationEngine.groovy](C:/repos/ai-worklog-framework/groovy/src/main/groovy/ai/worklog/framework/reconciliation/ReconciliationEngine.groovy)

Its existing reconciliation engine recognizes Jira, Git, GitHub, Jenkins, Argo CD and Tempo.

However, reconciliation support does not automatically guarantee that every operation has a unique, recoverable identity.

### Required operation lifecycle

```mermaid
stateDiagram-v2
    [*] --> PREPARED
    PREPARED --> AUTHORIZED
    AUTHORIZED --> DISPATCHED
    DISPATCHED --> SUCCEEDED
    DISPATCHED --> FAILED
    DISPATCHED --> UNKNOWN
    UNKNOWN --> RECONCILING
    RECONCILING --> SUCCEEDED
    RECONCILING --> FAILED
    RECONCILING --> ESCALATED
    FAILED --> RETRY_PENDING
    RETRY_PENDING --> AUTHORIZED
    SUCCEEDED --> VERIFIED
    VERIFIED --> [*]
```

Each operation class must define:

- Whether retry is safe.
- Whether idempotency is supported.
- How to identify an existing result.
- Which authority is required for another attempt.
- How to handle uncertain outcomes.
- Whether compensation is possible.

This is especially important before allowing any autonomous workflow involving external effects.

---

# 4. AI Memory Ingester — Newly identified technical gaps

## P0-08. Freshness propagation inconsistency

**Severity: Critical for automatic evidence consumption**

I identified a concrete source-level inconsistency that warrants an upstream regression test.

In [TicketRetrieval.groovy, line 61](C:/repos/ai-memory-ingester/lib/TicketRetrieval.groovy#L61), worklog chunks are assigned the pool name:

```groovy
'authoritative'
```

In [MemoryRetrieval.groovy, line 553](C:/repos/ai-memory-ingester/lib/MemoryRetrieval.groovy#L553), stale records are relabelled using:

```groovy
candidate.pool in ['state', 'authority']
```

The pool names differ.

| Component | Pool name |
|---|---|
| Ticket retrieval | `authoritative` |
| Signal grouping | `authority` |
| Freshness propagation | `authority` |

The signal fusion code preserves candidate metadata.

Consequently, a worklog candidate from the `authoritative` pool may escape stale-status propagation when the ticket capsule is stale.

The existing [retrieval test suite](C:/repos/ai-memory-ingester/tests/test_retrieval_suite.groovy#L40) checks stale ticket state and evidence ordering. Its inspected fixture already assigns stale freshness to the worklog chunk.

That can conceal the propagation problem.

### Required regression case

1. Create a stale ticket capsule.
2. Include an authoritative worklog chunk originally labelled fresh.
3. Include newer contradictory evidence.
4. Retrieve the ticket.
5. Verify the authoritative chunk cannot qualify as fresh supporting evidence.

This is a source-based finding. Runtime reproduction remains pending.

**Curator must independently reject stale or unverified applicable evidence until this behavior has been verified.**

---

## P0-09. Ticket facet collisions remain unresolved

This previously identified problem is still present.

[TicketKey.groovy](C:/repos/ai-memory-ingester/lib/TicketKey.groovy) removes non-alphanumeric characters when constructing ticket facets.

| Canonical ticket | Normalized facet |
|---|---|
| `AB1-23` | `ab123` |
| `AB-123` | `ab123` |

The same normalization also affects emitted worklog paths.

This can produce ambiguous associations during:

- Materialization.
- Ticket-state capsule generation.
- Historical retrieval.
- Evidence selection.
- Reindexing.
- Decision corroboration.

### Required resolution

Preserve canonical ticket identity from ingestion through retrieval.

The normalized facet can remain useful for search, but identity verification requires an independent canonical key.

Curator should never automatically apply a decision based solely on a normalized facet match.

---

## P0-10. Evidence independence is insufficiently defined

Memory Ingester can represent the same original information several times:

```mermaid
flowchart TD
    A[Original operator statement] --> B[Chat turn]
    B --> C[Worklog entry]
    C --> D[Ticket state capsule]
    D --> E[Resume digest]
    E --> F[Retrieved historical evidence]
    B --> F
    C --> F
    D --> F
```

Four retrieved records may represent one original observation.

The current specification requires independent corroboration, but does not establish a complete source-lineage model.

This creates a risk of circular confirmation.

### Recommended evidence fields

| Field | Purpose |
|---|---|
| `source_id` | Original source identity |
| `source_revision` | Source version |
| `canonical_ticket_key` | Verified ticket identity |
| `origin_event_id` | Original observation |
| `derived_from` | Parent evidence references |
| `observed_at` | When the event occurred |
| `available_at` | When the agent could access it |
| `authority_type` | Source classification |
| `workspace_id` | Workspace isolation |
| `independence_group` | Shared source lineage |

Curator must distinguish independent observations from multiple representations of the same evidence.

---

## P1-01. Bounded retrieval cannot establish conflict absence

The proposed retrieval interface uses:

```text
ai-memory-ingester ticket <KEY> --limit 20 --json
```

Consider a workload containing 500 historical records.

The first 20 results support a proposal. Record 21 contains an explicit operator instruction reversing it.

The current integration cannot guarantee that Curator sees that contradiction.

This is especially important for:

- Superseded decisions.
- Revoked preferences.
- Changed acceptance criteria.
- Recent operator overrides.
- Decisions involving multiple repositories.

### Recommendation

Separate historical retrieval from authoritative validity checks.

Curator should independently establish:

- Current decision validity.
- Latest applicable instructions.
- Revocation status.
- Scope compatibility.
- Relevant contradictions.

Search ranking should help discover supporting evidence. It cannot establish that no disqualifying evidence exists.

---

# 5. AI Worklog Framework — Remaining compatibility gaps

## P1-02. Delivery and closeout reports are primarily human-readable

The current implementations of:

- [DeliveryCommands.groovy](C:/repos/ai-worklog-framework/groovy/src/main/groovy/ai/worklog/framework/commands/DeliveryCommands.groovy)
- [CloseoutCommands.groovy](C:/repos/ai-worklog-framework/groovy/src/main/groovy/ai/worklog/framework/commands/CloseoutCommands.groovy)

render formatted console reports.

These are useful to an operator but insufficient as stable completion contracts without additional handling.

By comparison, the reconciliation command explicitly supports JSON output and distinguishes errors and blocking contradictions.

### Recommendation

Assess adding structured output for:

```text
ai-worklog delivery status <KEY> --json
ai-worklog closeout report <KEY> --json
```

A proposed completion report should expose:

- Required stages.
- Completed stages.
- Outstanding stages.
- Blocking conditions.
- Verification evidence.
- External observations.
- Observation timestamps.
- Source availability.
- Data freshness.

Do not rely on parsing terminal formatting or status indicators to determine autonomous completion.

---

## P1-03. No complete verification capability catalog

The v0.5 example refers to capabilities such as:

```json
{
  "verifier": "build-diagnosis"
}
```

and:

```json
{
  "capability": "build-log-read"
}
```

These are illustrative identifiers.

The Worklog Framework has Jenkins functionality, but the inspected command contracts and adapter methods did not establish the exact build-log retrieval and diagnosis interfaces assumed by this example.

Its Jenkins adapter exposes substantial build and job metadata support.

That does not demonstrate that the complete example can run through the existing adapter.

### Recommendation

Define a capability catalog before building the goal planner.

| Capability | Provider | Current assessment |
|---|---|---|
| Ticket state retrieval | Worklog | Available in source |
| Service catalog discovery | Worklog | Available in source |
| Historical ticket retrieval | Memory Ingester | Available in source |
| Jenkins job metadata | Worklog | Available in source |
| Jenkins build log retrieval | To verify | Unconfirmed |
| Repository revision inspection | Agent/Git | Adapter required |
| Regression test execution | Agent | Contract required |
| Criterion-level verification | Curator/Host | Required |
| Report delivery verification | Host | Required |
| Goal completion receipt | Host | Required |

The planner should select from discovered capabilities and account for their permissions, runtime availability and failure behavior.

---

## P1-04. Decision proposal authoring remains incomplete

The Worklog schema supports `proposed_answer`.

However, its existing decision commands primarily support adding and resolving decisions.

The v0.5 intermediate-gap model reduces this dependency, but legacy v2 and ticket-origin v3 still need a reliable proposal source.

The earlier recommendation for a dedicated proposal operation remains valid if the existing authoring workflow cannot satisfy the requirement safely.

This is no longer a blocker for every Curator workflow.

---

## P1-05. Worklog synchronization may create false state conflicts

This is an important interaction between the two systems.

AI Vault R-29 can update Worklog state after an applicable turn.

Curator requires invalidation when the current snapshot changes.

A legitimate Worklog synchronization may update:

- `updated_at`.
- Investigation findings.
- Progress.
- Next action.
- Session metadata.
- Worklog references.

The actual decision may be unchanged.

If Curator invalidates every pending response whenever any timestamp changes, it could repeatedly discard otherwise valid decisions.

### Recommendation

Define separate revision dimensions.

| Revision | Represents |
|---|---|
| `state_revision` | Any ticket state change |
| `decision_revision` | Changes affecting a specific decision |
| `scope_revision` | Repository, service or environment changes |
| `policy_revision` | Governance changes |
| `goal_revision` | Objective and acceptance changes |
| `evidence_revision` | Supporting evidence changes |

Initially, conservative invalidation is reasonable. A later optimization could permit selectively validated continuation when irrelevant state changes are proven harmless.

---

# 6. Internal v0.5 documentation inconsistencies

## 6.1. Automatic resolution versus confirmation-only registry access

[Specification — Automatic eligibility](C:/workspace/ai-curator/docs/specification.md#automatic-eligibility) states that a confirmation-only session should not contact the delegation register.

However, intermediate v3 decisions can obtain their proposal from a verified operator rule.

If rule discovery requires consulting that same register, confirmation-only operation may be unable to discover the proposal it should recommend.

### Required clarification

Separate:

- Permission to retrieve approved guidance.
- Permission to inspect applicable delegation.
- Permission to consume a delegation automatically.

Those are distinct operations.

---

## 6.2. L4 example assumes a compatible session mode

The worked [integration example](C:/workspace/ai-curator/docs/integration-plan.md#goal-example) demonstrates:

- Read-only investigation.
- A delegated formatting choice.
- PLAN mode.
- Report delivery.
- No further operator prompt.

AI Vault ordinarily starts in RESEARCH.

The example does not fully establish how the session reaches PLAN.

Resolve this through an explicitly permitted initial mode, a workload-specific transition policy or a revised example that remains within one authorized mode.

---

## 6.3. Completion requires a final live recheck after budget exhaustion

The specification permits a final read-only evaluation of already returned evidence after the last dispatch.

It also requires a final live recheck before `GOAL_VERIFIED`.

Those requirements can conflict.

For example:

```text
Maximum dispatches: 8
Dispatches consumed: 8
Required evidence collected: Yes
Final live recheck required: Yes
Remaining dispatches: 0
```

### Recommendation

Define separate budgets for:

- Agent operations.
- Verification reads.
- Recovery attempts.
- Replanning.
- Total wall-clock time.

Reserve sufficient verification capacity before starting the final operational step. If fresh proof cannot be obtained, keep the goal unverified.

---

## 6.4. Goal revision invalidation lacks dependency semantics

The specification says affected criteria and proof must be invalidated when a goal changes.

It does not define how to calculate the affected set.

Consider:

```text
C1: Implement the fix.
C2: Execute unit tests.
C3: Execute integration tests.
C4: Deploy to development.
C5: Verify development.
```

If the implementation changes, C2–C5 may all require invalidation.

The goal contract should define:

- Criterion dependencies.
- Artifact dependencies.
- Evidence dependencies.
- Transitive invalidation.
- Independent retained proof.

Without this, a completed ticket may contain obsolete verification evidence.

---

## 6.5. `STOPPED`, `WAIT` and `ESCALATE` require clearer lifecycle definitions

The current outcomes mix execution transitions and persistent workload status.

I recommend introducing an explicit workload lifecycle.

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> VALIDATING
    VALIDATING --> ACTIVE
    VALIDATING --> REJECTED

    ACTIVE --> WAITING_EXTERNAL
    ACTIVE --> WAITING_OPERATOR
    ACTIVE --> RECOVERING
    ACTIVE --> VERIFYING
    ACTIVE --> PAUSED
    ACTIVE --> CANCELLED

    WAITING_EXTERNAL --> ACTIVE
    WAITING_OPERATOR --> ACTIVE
    RECOVERING --> ACTIVE
    RECOVERING --> BLOCKED

    PAUSED --> ACTIVE
    BLOCKED --> ACTIVE

    VERIFYING --> ACTIVE
    VERIFYING --> COMPLETED

    CANCELLED --> [*]
    REJECTED --> [*]
    COMPLETED --> [*]
```

The lifecycle should remain separate from Worklog's existing ticket lifecycle.

A goal can be waiting while its associated ticket remains active.

---

## 6.6. Intermediate decisions still depend too heavily on explicit proposals

The intended architecture should handle a technical question such as:

> Which existing utility should I use to parse this configuration?

The best answer may emerge from inspecting repository conventions and existing implementations.

There may be:

- No open decision.
- No approved preference.
- No historical grant.
- No explicit operator proposal.

The current decision contract risks treating these cases as missing decisions.

### Recommendation

Introduce explicit decision categories.

| Category | Resolution basis |
|---|---|
| Factual | Authoritative evidence |
| Technical | Approved engineering boundaries and current repository facts |
| Preference | Approved reusable operator knowledge |
| Business | Explicit business requirements |
| Governance | Mandatory policy |
| Authorization | Current execution authority |
| Irreversible | Explicit approval and risk controls |

This is particularly important for achieving your goal of non-blocking execution.

An agent should be able to make routine technical choices within an already authorized implementation plan without requiring a separately approved preference for every detail.

---

# 7. Missing capability — Autonomous context acquisition

This is one of the largest remaining functional gaps.

The current architecture describes retrieval and factual investigation, but does not specify a complete strategy for resolving missing information before escalating.

Curator should be able to coordinate a progressively broader investigation within the authorized scope.

```mermaid
flowchart TD
    Q[Missing information] --> S[Inspect current ticket state]
    S --> R[Inspect repository]
    R --> C[Inspect service catalog]
    C --> W[Inspect worklog and related evidence]
    W --> M[Query historical memory]
    M --> D[Inspect permitted documentation]
    D --> L[Inspect live authoritative system]
    L --> V{Sufficient evidence?}
    V -->|Yes| A[Continue workload]
    V -->|No| E[Escalate remaining uncertainty]
```

The order should depend on the question.

### Proposed acquisition strategies

| Missing information | Preferred sources |
|---|---|
| Service ownership | Service catalog, repository configuration |
| Deployment strategy | Current pipeline, GitOps configuration |
| Technical convention | Repository code, tests, contribution guidance |
| Previous decision | Approved decision registry, ticket history |
| Business requirement | Jira, acceptance criteria, operator instructions |
| Root cause | Logs, diagnostics, current configuration |
| Workflow preference | Approved operator preference |
| Current deployment state | Authoritative external system |

Each investigation should have:

- A maximum lookup budget.
- Permitted source types.
- Scope constraints.
- Evidence-quality requirements.
- A stopping condition.
- A record of attempted sources.

Otherwise, autonomous investigation can become either excessively hesitant or an unbounded retrieval loop.

---

# 8. Missing capability — Learning from operator interventions

The current documentation intentionally defers general-purpose learning.

That is reasonable for the first implementation. However, some basic feedback infrastructure should be established early.

Consider this recurring pattern:

1. The agent asks which shell format to use.
2. You answer Windows CMD.
3. The same question appears in another workload.
4. You answer Windows CMD again.

Curator should eventually recognize that this question represents a reusable operator preference.

### Recommended lifecycle

```mermaid
flowchart LR
    A[Operator response] --> B[Record observation]
    B --> C[Identify recurring decision]
    C --> D[Create candidate]
    D --> E[Operator review]
    E -->|Approve| F[Reusable scoped preference]
    E -->|Reject| G[Discard candidate]
    F --> H[Future automatic resolution]
    H --> I[Observe corrections]
    I --> C
```

I recommend including a minimal feedback event contract in the initial architecture.

Automatic promotion should remain excluded.

This would prevent having to redesign the runtime event model later to support learning.

---

# 9. Missing operational specifications

The current documentation would benefit from the following additions before substantial implementation.

| Document | Priority | Purpose |
|---|---|---|
| `runtime-architecture.md` | P0 | Define concrete host runtime and component ownership |
| `goal-lifecycle.md` | P0 | Define lifecycle, transitions and terminal states |
| `delegation-registry.md` | P0 | Define approval persistence, verification and revocation |
| `state-ownership.md` | P0 | Resolve Worklog and Curator state overlap |
| `execution-semantics.md` | P0 | Define dispatch, idempotency, recovery and reconciliation |
| `goal-intake.md` | P0 | Define goal derivation and acceptance normalization |
| `capability-catalog.md` | P1 | Define available tools, providers and permissions |
| `context-acquisition.md` | P1 | Define proactive information discovery |
| `evidence-model.md` | P1 | Define provenance, independence and validity |
| `configuration.md` | P1 | Define runtime configuration and precedence |
| `observability.md` | P1 | Define structured events, metrics and troubleshooting |
| `deployment.md` | P1 | Define installation and runtime topology |
| `evaluation.md` | P1 | Define benchmarks and release thresholds |
| `migration.md` | P2 | Define contract evolution and state migration |
| `learning.md` | P2 | Define controlled learning from interventions |

These can be consolidated into fewer documents if preferred. The important part is resolving the architectural decisions they represent.

---

# 10. Implementation roadmap improvements

I would introduce a new **Phase 0 — Architecture and contract stabilization** before the existing five phases.

| Phase | Objective | Current readiness |
|---|---|---|
| **0** | Architecture decisions and contract stabilization | Required |
| **1** | Contract capture and synthetic fixtures | Ready to begin |
| **2** | Offline resolver and goal loop | Partially ready |
| **3** | Runtime integration and durable recovery | Blocked by architecture decisions |
| **4** | Live Vault pilot | Blocked by upstream governance |
| **5** | Release evaluation | Defined at a high level |

### Proposed Phase 0 checklist

- [ ] Select the concrete host runtime architecture.
- [ ] Define runtime ownership and deployment model.
- [ ] Define goal intake and normalization.
- [ ] Define workload lifecycle and state transitions.
- [ ] Define checkpoint and event contracts.
- [ ] Define delegation registry ownership.
- [ ] Define authority and configuration precedence.
- [ ] Resolve Vault mode-transition compatibility.
- [ ] Define Worklog and Curator state ownership.
- [ ] Define operation identity and recovery semantics.
- [ ] Define evidence independence and revision tracking.
- [ ] Resolve Memory Ingester freshness propagation.
- [ ] Establish capability discovery.
- [ ] Define verification and completion contracts.
- [ ] Define acceptance thresholds and evaluation datasets.

### Phase 0 acceptance criteria

1. Every runtime component has an explicit owner.
2. Every persistent state dimension has an authoritative source.
3. Every automatic decision has a documented authority basis.
4. Every operation class has a defined retry and reconciliation policy.
5. Every goal state has defined entry and exit conditions.
6. Every automatic transition is compatible with Vault governance.
7. Every completion claim is supported by machine-verifiable evidence.
8. No implementation-critical contract depends on an unidentified upstream capability.

---

# 11. Recommended architecture direction

My recommendation is to establish AI Curator as a dedicated local orchestration runtime with an independently testable decision engine and explicit agent adapters.

```mermaid
flowchart TB
    O[Operator] --> GI[Goal Intake]

    subgraph CURATOR[AI Curator Runtime]
        GI --> GM[Goal Manager]
        GM --> DP[Dependency Planner]
        DP --> DR[Decision Resolver]
        DR --> PE[Policy Evaluator]
        PE --> ES[Execution Scheduler]
        ES --> EV[Evidence Verifier]
        EV --> GA{Goal achieved?}
        GA -->|No| GM
        GM --> CP[(Checkpoint Store)]
        DR --> DG[(Delegation Registry)]
        EV --> AU[(Audit and Evidence)]
    end

    subgraph UPSTREAM[Existing Ecosystem]
        V[AI Vault]
        W[AI Worklog Framework]
        M[AI Memory Ingester]
    end

    V --> PE
    W --> GM
    M --> DR

    ES --> AA[Agent Adapters]
    AA --> CA[Cursor]
    AA --> CL[Claude Code]
    AA --> CO[Codex]

    GA -->|Yes| DONE[Verified Completion]
    GA -->|Blocked| ESC[Operator Escalation]
    ESC --> GM
```

This preserves your existing investments across all three upstream repositories and gives Curator a concrete operational purpose.

I would keep the initial implementation:

- Local.
- Single-operator.
- Harness-independent.
- CLI-first.
- Deterministic wherever possible.
- Compatible with existing Worklog tooling.
- Extensible through MCP later.
- Capable of durable pause and resume.
- Explicitly bounded by authority and budgets.

---

# 12. Final verdict

| Question | Verdict |
|---|---|
| Is the product vision coherent? | **Yes** |
| Is the existing ecosystem suitable? | **Yes, with modifications** |
| Can we begin collecting contract fixtures? | **Yes** |
| Can we begin standalone resolver development? | **Yes, after defining the core contracts** |
| Can we safely implement live autonomous ticket resolution immediately? | **No** |
| Is a major upstream rewrite required? | **No evidence of that currently** |
| Is another documentation stabilization pass justified? | **Yes** |

**My strongest recommendation is to introduce v0.6 as an architecture stabilization release before implementing the full runtime.**

The most important question to settle is no longer whether AI Curator can select an answer. It is whether AI Curator owns the runtime that keeps an agent progressing toward a goal, survives interruptions, safely recovers failed work and independently verifies completion.

That is the architectural decision on which the rest of the implementation depends.

No files were modified during this assessment.
