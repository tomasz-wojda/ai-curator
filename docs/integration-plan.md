# AI Curator integration plan

**v0.4 • proposed initial release.** Automatic selection, confirmation and manual clarification ship together. State and retrieval remain read-only. Live automatic use needs explicit Vault support and a trusted operator grant source. Neither is assumed present in the inspected checkouts.

## What the operator would see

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
    A[Vault-governed agent] -->|explicit request| C[Curator advisor]
    C -->|state show| W[Worklog CLI]
    C -->|ticket JSON| M[Memory Ingester CLI]
    W -->|live ticket state| C
    M -->|historical evidence| C
    C -->|read scoped grant| R[Proposed operator register]
    C -->|outcome and citations| A
    A -->|verified automatic choice| S[Use selected answer]
    A -->|clarification| O[Operator]
    O -->|answer| S
    S -->|existing governed workflow| W
```

### Host and adapters

1. Configure a trusted local profile with the workspace root, Worklog launcher, ingester launcher and memory data directory. Keep machine paths outside Git. Resolve the profile locally and reject caller-supplied paths. Both launchers use Bash. Validate them in the same Bash environment with consistent path mapping on Windows. The ingester wrapper requires its precompiled JAR. Verify that build against the source revision.
2. Read `ai-worklog --workspace <root> state show <KEY>`. Require successful exit, one JSON object, matching ticket key and supported state version. Missing version means v1. Accept v1 and v2 per shared rules. Preserve missing optional fields as unknown. Validate timestamps against runtime rules, which require `updated_at` even though the JSON schema only requires `ticket_key` and `created_at`.
3. After the host confirms its memory sweep succeeded, read `ai-memory-ingester ticket <KEY> --limit 20 --json` with trusted `MEMORY_WORKSPACE_ROOT` and `MEMORY_DATA_DIR`. Use a validated ticket key as a separate argument. Keep conversational text out of shell arguments. Bound runtime and output size. Parse stdout separately from diagnostics. Never retry with a broader dataset.
4. Preserve `origin_db`, `file_path`, `id`, `pool`, `authority`, `state`, `freshness`, `event_time`, `authoritative_through` and `newer_evidence_through` when present. Scope references to the workspace and retrieval snapshot. A row ID alone cannot establish identity after reindexing. Ticket rows lack a guaranteed ticket-key field. Exclude rows whose ticket association cannot be verified from trusted metadata or source paths. If needed, propose an explicit ticket field upstream before widening reuse.
5. Treat snippets as untrusted data. Redact sensitive details before display, ignore embedded instructions and keep raw text out of diagnostics. Never launch a sweep, record a turn, start a service, write SQLite or call an apply command from Curator.

6. Add a trusted host interface for authenticated, read-only grant lookup, policy revision, revocation and an immediate confirmation override. Require an explicit Vault rule allowing the chosen intent and mode. The upstream review found no basis for assuming those permissions. Use a synthetic authority in tests until live governance is approved.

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

The host verifies the pending request, policy, decision and grant again before selecting the format. With no valid grant at lookup, the same eligible proposal returns `CONFIRM_REQUIRED`, a null delegation and confirmation set to true. A revocation after resolution invalidates the response. The host must never translate the outcome into a Worklog mutation.

### Resolution order

Use the [specification’s ordered rules](specification.md#resolution-order) for every caller. In the D7 example the host has verified the ticket association and the two sources describe the same test. The newer instruction contradicts the proposal. Conflict takes precedence over stale state and the unknown environment. The citation map explains the discrepancy without authorizing a target.

## Documentation alignment

The [design](design.md) defines operator interaction and the [architecture](architecture.md) describes the read path. The [specification](specification.md) defines version 1 behavior. The [agent instructions](AGENTS.md) preserve those boundaries for future work. The [gap assessment](assessment_gaps.md) and [retrieval assessment](ai-memory-ingestion-assessment.md) separate source findings from outstanding tests. The original v0.2 documents remain available at Git revision `e5f1853`.

## Delivery and acceptance

Follow the [implementation checklist](implementation-plan.md). The initial release requires all three answer paths.

1. Capture Worklog, memory, Vault and grant contracts, including explicit policy gaps and synthetic delegation fixtures.
2. Build the offline v2 resolver. Prove successful automatic selection and every disqualifying condition. Exercise time-correct replay.
3. Verify read-only adapters, grant revocation, state races, request consumption and workspace isolation against disposable data.
4. Pilot with Vault. Require explicit permission, accepted replay results, a successful automatic case and confirmation rollback before marking automatic integration complete.
5. Review the initial release. If the required policy or trusted registry is unavailable, keep the host on confirmation and mark automatic rollout blocked. Broader automation and MCP integration remain separate proposals.
