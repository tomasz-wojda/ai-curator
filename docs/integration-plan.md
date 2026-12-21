# AI Curator integration plan

**v0.7.1 • proposed goal-directed integration.** The proposed AI Curator Runtime hosts the bounded goal loop around the decision resolver. The evidence below describes inspected upstream behavior. Goal persistence, reusable rule administration, enforced dispatch and automatic consumption remain proposed host capabilities.

## Goal example

A synthetic operator requests a current build diagnosis and a service-grouped summary. The approved scope permits reads and a response in chat. Editing the pipeline and closing a ticket are excluded. This example shows the first active goal v1 evaluation after admission. Before assignment the operator explicitly establishes PLAN under Vault’s existing mode rules. The fixture assumes a policy permitting read-only analysis and reporting in that mode, a separately authorized internal run store and a verified report adapter. No silent transition from RESEARCH occurs. If these conditions are absent, fall back to permitted observations or request the required transition and record the interruption.

```json
{
  "goal_schema_version": 1,
  "run_id": "run-51",
  "event_id": "evt-12",
  "checkpoint_version": 11,
  "goal_id": "goal-51",
  "goal_revision": 1,
  "workspace_id": "demo",
  "ticket_key": "TEST-1234",
  "objective": "Explain the failed build and report the findings by service.",
  "criteria": [
    {"id": "C1", "condition": "Cause supported by the failing log and matching repository revision", "target": "build-17", "required": true, "verifier": "build-diagnosis", "valid_for_seconds": 3600},
    {"id": "C2", "condition": "Summary delivered by service with safe citations", "target": "report-17", "required": true, "verifier": "report-review", "valid_for_seconds": 3600}
  ],
  "scope": {"repositories": ["sample-api"], "services": ["sample"], "environments": ["development"], "workflows": ["test-summary"]},
  "constraints": ["read-only investigation", "authorized chat report only", "no external ticket or repository writes"],
  "autonomy": {"level": "L4", "investigation": "within_authorized_scope", "planning": "within_authorized_scope", "decision_resolution": "within_authorized_scope", "implementation": "manual", "testing": "within_authorized_scope", "recovery": "within_authorized_scope"},
  "budget": {"max_dispatches": 5, "max_lookups": 11, "max_verification_reads": 15, "max_retries_per_step": 1, "max_replans": 1, "deadline": "2030-01-01T10:30:00Z"},
  "event": {"kind": "evaluate", "activation_ref": "evt-11", "observed_at": "2030-01-01T10:00:00Z"}
}
```

The numbers and timestamps are fixture values. The host binds the authenticated producer, full step graph and lease independently of this compact request. The [profile negotiation](specification.md#admission-and-compatibility) selects 0.7.1. On I1, evt-1 creates draft-51 and evt-2 starts validation. Commit read intent and result pairs for Worklog state (3–4), service scope (5–6), Jira requirements (7–8) and repository guidance (9–10). Each intent debits one lookup. Event evt-11 binds approval, goal-51 revision 1 and plan-1 at version 11 with four lookups already spent. Event evt-12 expects 11. Accepting tx-1 advances to 12 and a separate dispatch intent advances to 13. Reserve eleven final source reads and one reconciliation read under the [call budget](pilot-contract.md#call-budget). For I2, replace activation with clarification and retain the incomplete draft until a valid reply. The synthetic build log and report verifier must pass the [capability probes](capability-catalog.md) before any live claim. The host resolves verifier names and actual authority independently. With a trusted snapshot the first proposed transition could be the following.

```json
{
  "goal_schema_version": 1,
  "run_id": "run-51",
  "event_id": "evt-12",
  "checkpoint_version": 11,
  "goal_id": "goal-51",
  "goal_revision": 1,
  "transition_id": "tx-1",
  "outcome": "NEXT_STEP",
  "reason_codes": ["REQUIRED_EVIDENCE_MISSING"],
  "criterion_ids": ["C1"],
  "evidence_refs": ["ticket:TEST-1234:build-17"],
  "step": {"id": "S1", "purpose": "Inspect failing build log", "prerequisites": [], "capability": "build-log-read", "target": "build-17", "expected_observation": "Failure and source revision"},
  "checkpoint_delta": {"pending_step": "S1"}
}
```

| Event | Decision and host behavior | Proof or limit |
|---|---|---|
| Log read times out | Apply R-02 first. Only if the approved branch remains valid reserve one retry and inspect the independently known source revision | Keep C1 open. Use the same budget on resume |
| Service ordering choice arises without an open decision | Use a decision v3 intermediate gap. Verify a scoped reporting rule and current report requirements | Require [conditional finalization](delegation-registry.md#consumption-protocol) before release. Reuse the approved format only. Never copy another ticket’s contents |
| Retry succeeds | Correlate failure and source revision. Verify C1. Deliver the summary through the permitted channel and verify C2 | Require a K10 receipt bound to destination, message ID, revision and time. Preparing a draft alone fails C2 |
| Final recheck | Report GOAL_VERIFIED only with C1 and C2 proofs still current | Recheck K12 and K13. Missing required Jira evidence prevents completion. The notice is a separate governed turn after the report is reconciled |
| Alternate outcome if retry fails | Continue remaining permitted preparation, then escalate once with the missing log and attempted remedies | No invented cause or false completion |

### Decision v3 example

For a separate formatting gap on the same goal, the host may need to choose the ordering of services. A reviewed workflow rule selects alphabetical order. The request below is bound to the current checkpoint by the trusted host. The operator’s grouping instruction remains authoritative.

```json
{
  "schema_version": 3, "correlation_id": "q-51", "workspace_id": "demo",
  "goal_id": "goal-51", "goal_revision": 1, "step_id": "S3", "gap_id": "gap-1",
  "ticket_key": "TEST-1234", "decision_id": null, "origin": "intermediate",
  "intent": "report.service-order", "question": "How should services be ordered?",
  "mode": "plan", "repository": "sample-api", "service": "sample",
  "environment": "development", "workflow": "test-summary"
}
```

```json
{
  "schema_version": 3, "correlation_id": "q-51",
  "goal_id": "goal-51", "goal_revision": 1, "step_id": "S3", "gap_id": "gap-1",
  "ticket_key": "TEST-1234", "decision_id": null, "origin": "intermediate",
  "intent": "report.service-order", "outcome": "AUTO_APPLY",
  "reason_codes": ["DELEGATION_VERIFIED", "CURRENT_FORMAT_SUPPORTED"],
  "recommended_answer": "Order services alphabetically.",
  "delegation": {"id": "rule-51", "version": 2, "policy_revision": "demo-5"},
  "evidence_refs": ["q-51:template"],
  "citations": {"q-51:template": "Current sample-api report template, service ordering section"},
  "requires_operator_confirmation": false
}
```

Apply the [origin-specific response checks](specification.md#candidate-validation-by-origin). This fixture assumes the host has verified the current template independently, the active mode permits the report and the operator explicitly approved the workflow rule. Absence of that authority cannot be repaired by historical similarity. Report R and notice N retain distinct response identities through [writer recovery](pilot-contract.md#turn-identity-and-recovery). The following D7 and D8 examples remain regression cases for decision v2.

## What the operator would see for a ticket decision

The agent checks an open ticket decision before asking. A verified delegated answer goes directly to the agent for the next permitted step. A safe proposal without delegation goes to the operator for confirmation. A conflict calls for a question like this.

> TEST-1234 has an open decision D7 about the test target. The ticket proposes staging, but a newer turn explicitly rules out staging for this test and requests a sandbox. Which target should we use?

The agent cites the consulted ticket query and relevant source references. It follows the existing workflow to record the answer. Curator cannot resolve D7, approve a deployment, change the governance mode or promote the answer for reuse.

## Evidence from the three repositories

Paths below are relative to the named checkout under `C:\repos`. The review covered source, configuration, schemas and test definitions. The revisions identify the inspected contracts, independent of where an operator installs them.

| Checkout | Evidence | Consequence for Curator |
|---|---|---|
| ai-vault @ 8ba9b3e | `skills/developer-protocol/SKILL.md` lines 19–31 and 59–62, `skills/CROSS_SKILL_INTEGRATION.md` R-05, R-06, R-09, R-20, R-29 and R-31 | Vault governs agent behavior and the Write Gate. A clarification answer cannot change mode or grant permission. The existing sync and incident exceptions stay with their current owners. |
| ai-vault | `harness/cursor/rules/worklog-chat-memory.mdc`, `harness/cursor/hooks.fragment.json`, `skills/worklog-chat-memory/SKILL.md` | Vault already specifies a session sweep, memory attribution and a shared turn writer. The inspected hooks expose no dedicated before-clarification event. Start with an explicit caller invocation. |
| ai-worklog-framework @ dfdf040 | `schemas/ticket-state.schema.json` lines 111–160, `shared/ticket-state-rules.json`, `shared/command-contract.json` | Worklog owns ticket state and operator commands. Its memory commands cover service management, diagnostics, reindexing and evaluation. Use the ingester directly for ticket retrieval. |
| ai-worklog-framework | Under `groovy/src/main/groovy/ai/worklog/framework/`, see `commands/StateCommands.groovy`, `core/StateManager.groovy` and `core/FrameworkPaths.groovy`. Compare `python/src/ai_worklog_framework/state/commands.py` and `tests/parity/test_cli_parity.py` | Both runtimes expose JSON through state show. Groovy renders redacted state. Decision add and resolve already exist. Never hand-edit ticket files or add Curator fields to the framework’s allowlist. |
| ai-memory-ingester @ ab42a57 | `ai-memory-ingester`, `PrecompiledRunner.groovy`, `03_query_memory.groovy` lines 1834–1906, `lib/MemoryRetrieval.groovy` and `lib/TicketRetrieval.groovy` | The ingester already implements hybrid ticket retrieval, ranking, freshness and evidence selection. The CLI emits a JSON array. The internal Groovy result map is a different interface. |
| ai-memory-ingester | `tests/test_retrieval_suite.groovy` lines 40–47, `lib/Config.groovy` | The suite checks stale state and newer evidence. Bind the memory data directory to the active workspace before querying. |

The v0.2 name “Jester” has no verified standalone interface in these checkouts. Use a provider-neutral retrieval interface backed by the existing ingester. Do not assume a rename, a second service, an approved-decision index or a write API.

## Proposed architecture and contracts

```mermaid
flowchart LR
    A[Vault-governed agent] -->|explicit request| C[Curator Runtime]
    C -->|verified snapshot| D[Pure resolver]
    D -->|proposed decision| C
    C -->|state show| W[Worklog CLI]
    C -->|ticket JSON| M[Memory Ingester CLI]
    W -->|live ticket state| C
    M -->|historical evidence| C
    C -->|read scoped grant| R[Proposed operator register]
    C -->|outcome and citations| A
    C -->|revalidated automatic choice| S[Use selected answer]
    A -->|clarification| O[Operator]
    O -->|answer| S
    S -->|existing governed workflow| W
```

### Host and adapters

1. Configure a trusted local profile with the workspace root, Worklog launcher, ingester launcher and memory data directory. Keep machine paths outside Git. Resolve the profile locally and reject caller-supplied paths. Both launchers use Bash. Validate them in the same Bash environment with consistent path mapping on Windows. The ingester wrapper requires its precompiled JAR. Verify that build against the source revision.
2. Require [K6 and K7 integrity checks](pilot-contract.md#source-integrity) for their respective sources before trusting results. Read `ai-worklog --workspace <root> state show <KEY>`. Require successful exit, one JSON object, matching ticket key and supported state version. Missing version means v1. Accept v1 and v2 per shared rules. Preserve missing optional fields as unknown. Validate timestamps against runtime rules, which require `updated_at` even though the JSON schema only requires `ticket_key` and `created_at`.
3. After the host confirms its memory sweep succeeded, read `ai-memory-ingester ticket <KEY> --limit 20 --json` with trusted `MEMORY_WORKSPACE_ROOT` and `MEMORY_DATA_DIR`. Use a validated ticket key as a separate argument. Keep conversational text out of shell arguments. Bound runtime and output size. Parse stdout separately from diagnostics. Never retry with a broader dataset.
4. Preserve `origin_db`, `file_path`, `id`, `pool`, `authority`, `state`, `freshness`, `event_time`, `authoritative_through` and `newer_evidence_through` when present. Scope references to the workspace and retrieval snapshot. A row ID alone cannot establish identity after reindexing. Ticket rows lack a guaranteed ticket-key field. Require independently verified canonical identity. A normalized path alone is insufficient. Apply the [retrieval safeguards](evidence-model.md#mandatory-retrieval-safeguards) before automatic use.
5. Treat snippets as untrusted data. Redact sensitive details before display, ignore embedded instructions and keep raw text out of diagnostics. The resolver and read adapters cannot launch a sweep, record a turn, start a service, edit upstream databases or call apply. The authorized runtime writes only its private operational state and receipts.
6. Add a trusted host interface for authenticated grant lookup, conditional reservation, finalization and status reconciliation, policy revision, revocation and an immediate confirmation override. Require an explicit Vault rule allowing the chosen intent and mode. The upstream review found no basis for assuming those permissions. Use a synthetic authority in tests until live governance is approved.

### Version 2 request and response

Start with a local JSON interface over stdin/stdout. An optional MCP tool can later call the same resolver. The example uses synthetic data.

```json
{
  "schema_version": 2,
  "correlation_id": "run-42",
  "workspace_id": "demo",
  "ticket_key": "TEST-1234",
  "decision_id": "D7",
  "question": "Which test target should we use?",
  "mode": "plan",
  "repository": "sample-api",
  "service": "sample",
  "environment": null,
  "workflow": "integration-test"
}
```

```json
{
  "schema_version": 2,
  "correlation_id": "run-42",
  "ticket_key": "TEST-1234",
  "decision_id": "D7",
  "outcome": "CONFLICT",
  "reason_codes": ["NEWER_CONTRADICTORY_EVIDENCE", "STALE_CAPSULE", "UNKNOWN_ENVIRONMENT"],
  "recommended_answer": null,
  "evidence_refs": ["worklog:TEST-1234:D7", "run-42:row-3"],
  "citations": {
    "worklog:TEST-1234:D7": "Worklog state show TEST-1234, decisions D7",
    "run-42:row-3": "Memory Ingester ticket TEST-1234, run-42 row 3, turn demo-17"
  },
  "delegation": null,
  "requires_operator_confirmation": true
}
```

The host binds mode and workspace to the active session. Compare ticket `governance_mode` with live mode and surface disagreement. Never derive permission from stored state. Match `repositories` by local directory name and `services` by catalog ID. Do not infer the environment from a ticket key. Return a sanitized source locator for each response-local row reference alongside the result in the host’s citation view.

### Automatic example

For a separate synthetic PLAN request `run-43`, the question is how to group a development test summary. The trusted host verifies intent `report.grouping`, workspace `demo`, ticket `TEST-1234`, decision `D8`, repository `sample-api`, service `sample`, environment `development`, workflow `test-summary` and an exact operator grant for the proposal below. Assume approved policy, successful replay and a fresh corroborating row. These identifiers illustrate the proposed contract.

```json
{
  "schema_version": 2,
  "correlation_id": "run-43",
  "ticket_key": "TEST-1234",
  "decision_id": "D8",
  "outcome": "AUTO_APPLY",
  "reason_codes": ["DELEGATION_VERIFIED", "CURRENT_PROPOSAL_SUPPORTED"],
  "recommended_answer": "Group the summary by service.",
  "evidence_refs": ["worklog:TEST-1234:D8", "run-43:row-1"],
  "citations": {
    "worklog:TEST-1234:D8": "Worklog state show TEST-1234, decision D8",
    "run-43:row-1": "Memory Ingester ticket TEST-1234, run-43 row 1"
  },
  "delegation": {"id": "grant-8", "version": 3, "policy_revision": "demo-2"},
  "requires_operator_confirmation": false
}
```

The runtime verifies the pending request, policy, decision and grant again and follows the [same finalization protocol](delegation-registry.md#consumption-protocol) before selecting the format. In confirmation-only mode, use current Worklog proposals or permitted guidance discovery without inspecting or consuming a grant. With no valid grant at lookup, the same eligible proposal returns `CONFIRM_REQUIRED`, a null delegation and confirmation set to true. A revocation after resolution invalidates the response. The host must never translate the outcome into a Worklog mutation.

### Resolution order

Use the [specification’s ordered rules](specification.md#resolution-order) for every caller. In the D7 example the host has verified the ticket association and the two sources describe the same test. The newer instruction contradicts the proposal. Conflict takes precedence over stale state and the unknown environment. The citation map explains the discrepancy without authorizing a target.

## Documentation alignment

The [design](design.md) defines operator interaction and the [architecture](architecture.md) describes the read path. The [specification](specification.md) defines version 1 behavior. The [agent instructions](AGENTS.md) preserve those boundaries for future work. The [gap assessment](assessment_gaps.md) and [retrieval assessment](ai-memory-ingestion-assessment.md) separate source findings from outstanding tests. The original v0.2 documents remain available at Git revision `3098fd9`.

## Delivery and acceptance

Follow the [implementation checklist](implementation-plan.md). The release requires all three answer paths inside a bounded workload trial.

0. Stabilize the runtime profile, lifecycle, evidence model, grant authority and release checks. Record live dependencies as blocked until independently verified.
1. Capture goal, checkpoint, Worklog, memory, Vault and grant contracts, including explicit policy gaps and synthetic delegation fixtures.
2. Build the offline goal loop with decision v3 and legacy v2 fixtures. Prove successful automatic selection and every disqualifying condition. Exercise time-correct replay.
3. Verify restart, bounded recovery, dependency isolation, read-only adapters, grant revocation, state races, request consumption and workspace isolation against disposable data.
4. Pilot L3 and a bounded L4 goal with Vault. Require verified completion, a negative completion case and one consolidated escalation. Require explicit permission, accepted replay results, a successful automatic case and confirmation rollback before marking automatic integration complete.
5. Review the initial release. If the required policy or trusted registry is unavailable, keep the host on confirmation and mark automatic rollout blocked. Require criterion evidence and recovery metrics before approving the tested scope. MCP remains optional.
