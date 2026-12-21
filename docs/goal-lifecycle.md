# Goal intake and lifecycle

**v0.7.1 · proposed operating rules for goal v1**

## Intake

**Draft v1.** Before activation, use `draft_schema_version=1`, draft_id, run_id, workspace_id, ticket_key, authenticated operator reference, instruction reference, live mode, source revisions, permitted read IDs, max_lookups, consumed lookups, UTC deadline, unresolved fields and nullable pending_issue_id. Bind the negotiated profile and event identity. Use the tighter host or operator limits. No persistence authority means ordinary clarification outside the runtime. Never start discovery on invalid identity or missing limits.

For I2 with unclear scope, create the draft, validate it, use only approved [durable discovery reads](execution-semantics.md#discovery-accounting) and enter WAITING_OPERATOR with one question. No invented target, criterion or verifier. A matching authenticated answer returns to VALIDATING with the remaining budget. Decline ends incomplete intake as REJECTED. For I1 the explicit diagnosis and delivery request can proceed directly through validation. Activation binds draft ID, approval source and revision, normalized goal v1, plan revision, evidence and cost reservations atomically. Carry discovery usage and the earliest deadline forward. No effect or goal evaluation before activation.

An instruction such as “Pick up TEST-1234 and resolve it” starts discovery. It does not by itself approve deployment, a Jira transition or a production change.

1. Bind workspace, ticket, operator, requested limits and live mode. Locate an existing run by workspace, ticket and approved goal identity. Offer resume only for a matching revision and ownership. If Worklog exists without a checkpoint, rebuild a draft from current sources and reverify prior claims.
2. Pin the [required source manifest](pilot-contract.md#source-manifest) and approved exclusions. Collect current Jira description and acceptance criteria, Worklog state, scoped repository guidance, service ownership and relevant history through [bounded acquisition](capability-catalog.md#context-acquisition). Record missing or inaccessible sources.
3. Build a requirement ledger. Each entry has ID, source locator and revision, authority, original intent, classification, target, required flag, dependencies, verifier, freshness limit and unresolved assumptions. Keep untrusted source text out of executable instructions.
4. Distinguish the following classes. Preserve all explicit required outcomes. Do not add a release, deployment or closure obligation merely because a similar ticket included one.
5. Check measurability, capability availability, acyclic dependencies, budget and permission boundaries. Propose a narrower deliverable only with operator agreement. An unavailable required verifier blocks that criterion.
6. Activate automatically only when the assignment unambiguously entails the normalized scope and preauthorized policy permits intake. Otherwise present one concise clarification covering unresolved business choices. Capture the effective instruction and revision. Never ask for a second approval solely to repeat an unchanged, authorized objective.

| Class | Derivation and treatment |
|---|---|
| Explicit operator objective | Defines requested deliverable subject to governance. Surface disagreement with the ticket |
| Ticket requirement | Preserve current business acceptance criteria and explicit delivery obligations. Jira owns board state |
| Repository requirement | Apply applicable engineering checks to touched scope. Cite the controlling revision |
| Governance constraint | Mandatory Vault controls and external gates cannot be weakened by an objective |
| Technical prerequisite | May be derived from observed dependencies. Record why it is necessary. It cannot broaden business scope |
| Optional improvement | Exclude from required completion and from dispatch unless explicitly included |

If there are no acceptance criteria, derive only mechanically evident checks from an explicit deliverable. “Explain why build 17 failed” can require attributable logs, matching source revision and a delivered explanation. “Resolve the issue” with no defect description needs clarification. If Jira and Worklog disagree, investigate and surface the conflict. Do not silently drop either requirement.

A changed business criterion creates a pending revision. Pause affected dispatches, summarize the delta, obtain authorization, then increment goal_revision and rebuild affected proof. Unchanged independent work may continue only if it cannot prejudice the pending change. Never restart a failed goal with fresh budgets to evade a limit.

## Durable lifecycle

A goal outcome describes one evaluation. The persisted state describes what can happen next. Track branch holds separately. The table lists permitted transitions. Each nonterminal state accepts authenticated cancellation to CANCELLED and hard expiry to EXHAUSTED. At commit check ownership first, then already committed terminal status, cancellation, deadline, policy and the proposed event. Stop new sends on a pending cancellation. Process concurrent requests in durable order with cancellation first among queued events. Only a fenced owner commits. Retain the interrupted state, outstanding obligations and draft or active discriminator on every hold. Invalid transitions are rejected without dispatch.

| State | Entry | Allowed exit |
|---|---|---|
| CREATED | Intake draft with owner and ticket | VALIDATING |
| VALIDATING | Bind criteria, capabilities and authority | ACTIVE on admission or safe continuation, RECOVERING for admitted uncertainty, WAITING_EXTERNAL or VERIFYING on guarded restoration, WAITING_OPERATOR for ambiguity or unanswered issue, BLOCKED for missing capability, REJECTED for invalid assignment |
| ACTIVE | At least one admissible evaluation or pending dispatch | ACTIVE after progress, RECOVERING, VERIFYING, WAITING_EXTERNAL, WAITING_OPERATOR, BLOCKED or PAUSED |
| RECOVERING | Failed step or uncertain effect | ACTIVE after reconciliation or approved replan, WAITING_EXTERNAL, WAITING_OPERATOR, BLOCKED or PAUSED |
| WAITING_EXTERNAL | No independent work and a known external event or timer | ACTIVE or RECOVERING after a verified wake, BLOCKED on exhausted recovery, PAUSED on request |
| WAITING_OPERATOR | Actionable question sent and no independent work | VALIDATING on objective change or incomplete intake, REJECTED on draft decline, RECOVERING for unresolved effects, VERIFYING for interrupted verification, ACTIVE on valid work answer, BLOCKED if unsatisfied, PAUSED on request |
| BLOCKED | No safe next step or missing capability | VALIDATING when constraints change, RECOVERING only for admitted operations requiring reconciliation, PAUSED on request |
| PAUSED | Explicit suspension with preserved checkpoint | VALIDATING after authenticated resume and reconciliation |
| VERIFYING | Required evidence appears complete | COMPLETED after final proof, ACTIVE for missing checks, WAITING_EXTERNAL, WAITING_OPERATOR, RECOVERING or BLOCKED, PAUSED on request |
| COMPLETED, REJECTED, CANCELLED, EXHAUSTED | Terminal disposition | No dispatch. Any further work requires a separately authorized run linked to the prior disposition |

**Phase guards override generic exits.** A draft may occupy CREATED, VALIDATING, WAITING_OPERATOR, BLOCKED or PAUSED and may terminate by rejection, cancellation or exhaustion. BLOCKED drafts return only through VALIDATING for progress. Never evaluate, consume a grant or enter active recovery for a draft. Draft replies bind the draft, pending issue and current checkpoint. An admitted reply also binds the goal revision. Declining a question on an admitted goal holds the affected work without rejecting intake.

On pause save the prior state, unresolved issues, wake ID, pending attempts, verification cursor, holds, costs and deadline. Resume commits VALIDATING under fresh ownership. For an admitted run restore in priority order after checking global stop conditions and revalidating authority.

| Condition | Guarded exit |
|---|---|
| Unknown effect or interrupted recovery | RECOVERING with all resource holds intact. No resend |
| Required capability absent or unresolved prior block | BLOCKED with reason |
| Unanswered issue and no independent work | WAITING_OPERATOR with the original issue ID. No duplicate question |
| Pending external wait and no ready work | WAITING_EXTERNAL with the same wake identity. Process a queued wake once after restoration |
| Interrupted verification with valid prerequisites | VERIFYING at the earliest outstanding check. Revalidate retained proof |
| Invalidated proof or ready independent work | ACTIVE only for eligible steps. Preserve dependent holds and reopen invalid checks |

Pause is rejected in CREATED and VALIDATING, including during resume validation. Use cancellation to abandon intake. Other nonterminal states accept pause, with repeat pause a no-op. Resume through VALIDATING restores outstanding holds, including an unanswered intake question, and checks prior operations before allowing ACTIVE. Resume with uncertain effects enters RECOVERING. Invalid draft contents after creation lead through VALIDATING to REJECTED. During VALIDATING, a draft read intent or result may keep the draft in VALIDATING. Never infer activation from a successful read. A usable final reserve permits VERIFYING after the last dispatch. Enter EXHAUSTED only at the deadline or when no mandatory path can still finish due to exhausted hard budgets. Missing capability alone is BLOCKED. No terminal state accepts a control transition.

NEXT_STEP and RESOLVE_GAP normally keep the run ACTIVE. REPLAN enters RECOVERING. WAIT requires a named wake condition or explicit resume. ESCALATE can leave independent branches ACTIVE. If no branch is ready, use WAITING_OPERATOR or BLOCKED. GOAL_VERIFIED maps only to COMPLETED. STOPPED carries a reason. Cancellation and hard limits map to CANCELLED and EXHAUSTED. Lost ownership stops the stale worker only. It cannot write a terminal state over the active owner.

A hard deadline ends new work even during pause. Final reconciliation of outstanding effects remains a separate safety obligation. Record unresolved effects in the terminal report and quarantine those resources until reconciled. A terminal record is immutable. Append later observations as linked receipts. A newly invalidated completed result requires a correction notice and a new authorized run, never a silent rewrite.

## Operator experience

Show verified criteria, what remains, the next permitted step and any estimate derived from observed data. For escalation include the affected criteria, attempted sources and remedies, safe evidence, options, exact input needed and work still proceeding. Deduplicate by goal revision, issue and material facts. A mandatory prompt takes priority. An answer must match the pending issue, session and revision before it unblocks anything.
