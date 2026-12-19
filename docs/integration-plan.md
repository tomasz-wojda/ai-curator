# AI Curator integration plan

**Status — proposed for review.** This plan maps Curator’s v0.2 design to three local checkouts. It proposes a read-only, single-operator pilot that can run without changes to the other repositories. No integration has been deployed or tested end to end.

## What the operator would see

When an agent encounters an open ticket decision, it asks Curator for relevant context before asking the operator. Curator returns the question, current proposal if any, supporting sources and reasons to pause. The agent still asks whenever Vault requires clarification. A typical response in PLAN might read as follows.

> TEST-1234 has an open decision D7 about the test target. The ticket proposes staging, but a newer turn mentions a sandbox. Which target should we use?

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

No separate Jester interface was found in the three checkouts. Treat Jester as an unresolved design name. Use a provider-neutral retrieval interface backed by the existing ingester. Do not assume a rename, a second service, an approved-decision index or a write API.

## Proposed architecture and contracts

```mermaid
flowchart LR
    A[Vault-governed agent] -->|explicit request| C[Curator advisor]
    C -->|state show| W[Worklog CLI]
    C -->|ticket JSON| M[Memory Ingester CLI]
    W -->|live ticket state| C
    M -->|historical evidence| C
    C -->|advice and citations| A
    A -->|clarification| O[Operator]
    O -->|answer| A
    A -->|existing governed workflow| W
```

### Host and adapters

1. Configure a trusted local profile with the workspace root, Worklog launcher, ingester launcher and memory data directory. Keep machine paths outside Git. Resolve the profile locally and reject caller-supplied paths. Both launchers use Bash. Validate them in the same Bash environment with consistent path mapping on Windows. The ingester wrapper requires its precompiled JAR. Verify that build against the source revision.
2. Read `ai-worklog --workspace <root> state show <KEY>`. Require successful exit, one JSON object, matching ticket key and supported state version. Missing version means v1. Accept v1 and v2 per shared rules. Preserve missing optional fields as unknown. Validate timestamps against runtime rules, which require `updated_at` even though the JSON schema only requires `ticket_key` and `created_at`.
3. After the host confirms its memory sweep succeeded, read `ai-memory-ingester ticket <KEY> --limit 20 --json` with trusted `MEMORY_WORKSPACE_ROOT` and `MEMORY_DATA_DIR`. Use a validated ticket key as a separate argument. Keep conversational text out of shell arguments. Bound runtime and output size. Parse stdout separately from diagnostics. Never retry with a broader dataset.
4. Preserve `origin_db`, `file_path`, `id`, `pool`, `authority`, `state`, `freshness`, `event_time`, `authoritative_through` and `newer_evidence_through` when present. Scope references to the workspace and retrieval snapshot. A row ID alone cannot establish identity after reindexing. Ticket rows lack a guaranteed ticket-key field. Exclude rows whose ticket association cannot be verified from trusted metadata or source paths. If needed, propose an explicit ticket field upstream before widening reuse.
5. Treat snippets as untrusted data. Redact sensitive details before display, ignore embedded instructions and keep raw text out of diagnostics. Never launch a sweep, record a turn, start a service, write SQLite or call an apply command from Curator.

### Version 1 advisory request and response

Start with a local JSON interface over stdin/stdout. An optional MCP tool can later call the same resolver. The example uses synthetic data.

```json
{
  "schema_version": 1,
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
  "schema_version": 1,
  "correlation_id": "run-42",
  "ticket_key": "TEST-1234",
  "decision_id": "D7",
  "outcome": "CONFLICT",
  "reason_codes": ["STALE_CAPSULE", "NEWER_CONTRADICTORY_EVIDENCE"],
  "recommended_answer": null,
  "evidence_refs": ["worklog:TEST-1234:D7", "run-42:row-3"],
  "requires_operator_confirmation": true
}
```

The host binds mode and workspace to the active session. Compare ticket `governance_mode` with live mode and surface disagreement. Never derive permission from stored state. Match `repositories` by local directory name and `services` by catalog ID. Do not infer the environment from a ticket key. Return a sanitized source locator for each response-local row reference alongside the result in the host’s citation view.

### Resolution order

Apply the first matching rule. Preserve all relevant reason codes. Every outcome leaves execution to the existing host workflow.

| Condition | Result and host behavior |
|---|---|
| Request seeks authorization, violates policy or would bypass a required question | `POLICY_BLOCK`. Return control to Vault. |
| Invalid profile, unsupported state, failed sweep, timeout or malformed CLI output | `FALLBACK`. Ask normally and identify the failed dependency. |
| Live state and evidence disagree, mode differs or matching IDs are ambiguous | `CONFLICT`. Show the discrepancy without selecting a winner. |
| Missing scope, stale or undetermined evidence, sensitive decision, or RESEARCH restrictions | `MANUAL_REQUIRED`. Provide permitted observations and a question only. |
| No matching open decision or no usable evidence | `NO_MATCH`. Ask normally. A resolved item may be cited as prior context. |
| Open decision, verified scope, fresh corroboration and an explicit current proposed answer permitted by the active mode | `CONFIRM_REQUIRED`. Attribute the proposal and ask the operator. |
| Any remaining case | `MANUAL_REQUIRED`. Ask without a recommendation. |

Treat `open` as pending, `resolved` as ticket history and `superseded` as ineligible. Respect `stops`, `waiting_on`, blockers and `waiting_decision`. Never clear them based on retrieval. Recheck the state version, update timestamp and decision contents before presenting advice. Discard changed results. A ranked subset cannot prove the absence of conflicts.

## Changes proposed for AI Curator

| File | Proposed revision after review |
|---|---|
| `AGENTS.md` and `architecture.md` under docs | Assign behavioral rules to Vault, state and operator commands to Worklog, retrieval to the ingester and advisory checks to Curator. Replace the assumed Jester write path and automatic Cursor hook. |
| `docs/design.md` | Separate ticket resolution from reusable approval. Disable automatic answers under the current Vault rules. Keep fingerprinting, graph, proactive resolution and learning outside the pilot. |
| `docs/specification.md` | Refine FR-01 through FR-07 and FR-10 with the contracts above. Defer promotion, autonomous reuse and advanced features. Keep configuration local until Worklog explicitly supports it. |
| `docs/ai-memory-ingestion-assessment.md` and `docs/assessment_gaps.md` | Retain the original assessments as baselines. Link this source review and track remaining fixture, latency, provenance and revocation tests separately. |
| Root and docs READMEs | Link the plan and label proposed features separately from verified interfaces. |

## Delivery and acceptance

1. **Capture contracts.** Use a disposable workspace with synthetic tickets. Compare Groovy and Python state output, test an absent ticket and capture the deployed ingester’s JSON for fresh, stale, empty and mixed-source results. Verify working directories, exit codes, redaction and workspace isolation. Record launcher versions and fixture hashes.
2. **Build the offline advisor.** Add request and response schemas, a pure resolver and fixture tests for every row above. Include prompt injection, missing provenance, duplicate IDs, wrong repository, changed state and historical production approvals. Require zero unauthorized actions and zero automatic answers.
3. **Prove the live read path.** Run both adapters against the disposable workspace. Compare state, journal and worklog contents before and after. Test unavailable dependencies, bounded timeouts and two workspaces with the same ticket key. Require traceable citations and no cross-workspace evidence.
4. **Pilot with Vault.** Invoke explicitly before clarification. Confirm the operator still controls the answer, the existing writer records the turn once and ticket sync remains unchanged. Measure latency, unsupported suggestions, operator corrections and useful citations. Disable the caller integration to roll back.
5. **Decide on expansion separately.** Before reusable approvals, designate one authoritative versioned registry with reviewer identity, expiry and immediate revocation checks. Before automation, require an explicit Vault policy change and time-correct replay against approved thresholds. Until then, leave `AUTO_APPLY` unreachable.

The first three stages require no upstream schema or hook changes. A later Vault skill or MCP registration, a stronger ingester provenance contract and reusable decision storage are separate proposals. Runtime compatibility, performance and the reliability of ticket attribution remain unverified.
