# AI Memory Ingester suitability assessment

**v0.7.1 • source review of the ticket path • runtime evaluation pending**

The original assessment protocol is preserved in AI Curator revision `3098fd9`. This update evaluates the local `ai-memory-ingester` checkout at `ab42a57` against the proposed initial release. See the [integration evidence](integration-plan.md#evidence-from-the-three-repositories) for Vault and Worklog revisions.

## Recommendation

Use the existing ticket CLI for a disposable integration trial. The ingester already assembles ticket evidence and computes freshness. Avoid a second index, retrieval service or Curator reranker. The primary open question is whether each returned row can be reliably attributed to the requested workspace and ticket.

## Compatibility matrix

All paths in this table are relative to the ingester checkout. Source evidence describes intended behavior. Tests listed here were inspected without execution.

| Capability | Source evidence | Pilot assessment |
|---|---|---|
| Ticket command | `ai-memory-ingester`, `PrecompiledRunner.groovy`, `03_query_memory.groovy` | Ticket dispatch exists. Verify installed JAR parity and Bash path handling on the target machine |
| Historical retrieval | `lib/TicketRetrieval.groovy`, `lib/MemoryRetrieval.groovy` | Ticket state, authoritative worklogs, turns and additional evidence feed ranking. A bounded result cannot establish completeness |
| Freshness | `lib/TicketFreshness.groovy`, `tests/test_retrieval_suite.groovy` | Stale capsules and newer evidence have explicit handling. Compare with current Worklog state before use |
| Provenance | `03_query_memory.groovy` functions `toJsonRow`, `ticketJsonRow`, `enhancedJsonFields` | Database, path, row ID and timing fields are available. No guaranteed dedicated ticket key in every output row |
| Workspace isolation | `lib/Config.groovy` | Workspace root and data directory can be selected separately. Verify their association in a trusted profile |
| Journal and indexing | `08_record_event.groovy`, `07_sweep_memory.groovy` | Existing mechanisms remain under host governance. Neither operation belongs in the advisor |
| Reusable approval and revocation | No verified approval registry in the inspected ticket path | Required from the trusted host for automatic use. Historical answers cannot authorize reuse |

## Retrieval contract

Use the [host and adapter instructions](integration-plan.md#host-and-adapters). The pilot requests `ticket <KEY> --limit 20 --json` without conversational search terms. The CLI returns an array of snippets and metadata. The internal result map and budget-packed context command have different semantics. Do not silently substitute generic search, a resume digest or another dataset.

Preserve origin, path, ID, pool, authority, timestamps and freshness when available. Resolve a safe locator within the current request. Exclude rows with ambiguous source identity, unverified ticket membership or unsafe content. If no rows survive, use the [resolution order](specification.md#resolution-order). Never treat a high score or a source label as approval.

## Goal evidence and replay

The goal loop uses history to discover ownership, prior diagnoses, failed approaches and upcoming dependencies. Treat these as leads. Verify current facts against live sources. A retrieved solution cannot prove that the current artifact passed or that Jira changed state. Keep a criterion’s proof separate from the history that suggested the investigation.

A reusable preference travels through the authenticated operator register. Keep the ingester query bound to the active ticket even when the preference spans tickets. Exclude Curator receipts and their derivative summaries from independent corroboration. A prior turn containing the desired answer is neither an operator grant nor an execution instruction.

For each replay event retain original source lineage, observed time, availability time, scope and target revision. Only facts available at that event count. Test a future approval, a stale proof, an amended goal, a reindexed row, a same-key foreign workspace and two distinct keys sharing a normalized facet. See [M3 and the ticket identity checks](upstream-changes.md#4-ai-memory-ingester).

If retrieval fails, mark the dependent choice unavailable. Continue independent checks supported by other live evidence when policy permits. Do not infer completion from an old capsule or broaden the query.

## Response identity under replay

The two-response pilot depends on more than query accuracy. `lib/JournalEvent.groovy:117–139` uses the source and prompt pair when present and derives the logical key from the prompt. `lib/JournalStore.groovy:53–69` may return an existing observation. Test the same assignment with different reply content, identical retries and a reused response ID with conflicting content. Distinguish the two logical turns, preserve the original assignment link and reconcile both audit entries through the Vault writer. Block live use until [S19 and the upstream writer checks](upstream-changes.md#response-identity-and-interrupted-writes) pass. This remains a source-level risk until reproduced.

## Read-only query admission

The query entry point calls `Config.ensureDataDir` (`03_query_memory.groovy:19`, `lib/Config.groovy:400–404`). A missing directory can be created. `lib/TicketRetrieval.groovy:199–204` can return an empty list for a missing database and uses a normal SQLite connection. One remaining source can still return plausible rows.

Require [K7](pilot-contract.md#source-integrity) before depending on an array. Test an absent root without creating it, a missing or unreadable database, removal between check and open and a healthy zero-hit control. Compare files before and after, including side files. Verify per-source identity and health against the actual query. Disable unsafe access until the launcher or adapter can enforce it. S18 complements the freshness and collision tests.

## v0.7.1 release blockers

| Finding | Source evidence at ab42a57 | Required behavior |
|---|---|---|
| Freshness propagation | `lib/TicketRetrieval.groovy` line 61 emits authoritative. `lib/MemoryRetrieval.groovy` line 553 checks authority. The inspected `tests/test_retrieval_suite.groovy` fixture near line 197 already labels a chunk stale | Start with a fresh chunk under a stale capsule. Verify effective status through fusion and CLI output. Treat the source mismatch as a risk pending reproduction |
| Identity collision | `lib/TicketKey.groovy` and `lib/WorklogEmitter.groovy` use a reduced facet | Test AB1-23 and AB-123 on emission, retrieval, neighbors and rebuild. No fallback to a path match alone |
| Circular corroboration | Capsules, worklog chunks, turn projections and receipts may share a root | Group by verified origin. A derivative cannot independently confirm its own parent |
| Bounded conflicts | A fixed ticket window can omit contrary material | Test rank 21 with a limit of 20. Require separate current authoritative coverage or withhold all recommendations |

Use the [evidence model](evidence-model.md) and [stabilization cases](implementation-plan.md#stabilization-regression-cases). A clean source review cannot clear these runtime checks.

## Verification protocol

1. Build synthetic fixtures for two workspaces with the same ticket key, two services with similar questions and an unrelated ticket. Include known source locations and expected exclusions.
2. Run the existing host synchronization process separately. Capture the launcher revision, JAR identity, environment, corpus size and sanitized CLI output.
3. Compare fresh and stale worklogs, a newer contradictory turn, a missing capsule and an empty result. Check retained evidence against live Worklog state and expected citations.
4. Repeat after reindexing in the disposable workspace. Ensure previous row IDs cannot silently resolve to a different source. Test denied access, malformed JSON, timeouts and injected instructions.
5. Check for cross-workspace disclosure and unexpected changes to journals, ticket state and indexes. Record retrieval and end-to-end p50 and p95 latency, citation accuracy and inappropriate suggestions.
6. If attribution cannot be verified, keep affected rows excluded and propose explicit ticket identity in the upstream JSON contract. Do not widen retrieval to compensate.

## Assessment record

Retain the original weighting for future comparison. Ingestion and provenance, retrieval relevance, and decision compatibility each carry 20 points. Reliability and governance each carry 15 points. Performance carries 10 points. Record evidence, fixture, revision, observed output, status, owner and corrective action per check. Report coverage separately and leave unevaluated categories unscored.

No numerical score or production-readiness verdict is justified by this source review. Verify the separate operator register and its revocation behavior during initial delivery. Replay cases with identical memory evidence and different grant versions. Only the exact active delegation can support automatic selection. Reindexing or deleting a memory row must never create a grant. If corroboration disappears, the agent must ask again.
