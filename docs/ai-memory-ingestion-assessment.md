# AI Memory Ingestion — Suitability Assessment for AI Curator

## Purpose and evidence status
Evaluate the **existing, separate AI Memory Ingestion repository** against AI Curator's requirements and Jester's emerging retrieval responsibilities. This is an **assessment protocol, not a completed repository audit**. No code, tests, or live interfaces have yet been inspected.

## Candidate architectures
A. AI Memory Ingestion prepares content → Jester indexes/retrieves → Curator evaluates decisions.
B. AI Memory Ingestion supplies both ingestion and retrieval → Curator uses an adapter, if its capabilities are sufficient.
C. Split responsibilities differently after inspecting existing code. Avoid duplicate storage/indexing and unjustified coupling.

## Inspection procedure
1. Inventory repository tree, README, dependency manifests, CLI/API entry points, schema and tests.
2. Trace ingestion end to end: input → parsing/OCR → normalization → chunking → metadata → persistence.
3. Trace retrieval if present: FTS5 queries, filters, cross-encoder reranking, semantic/vector features, ranking fusion and source provenance.
4. Inspect dataset boundaries, incremental updates, deduplication, versioning, deletion, access controls and error handling.
5. Compare actual interfaces against Curator's decision record and Jester adapter requirements.
6. Execute reproducible fixture-based tests and measure latency, correctness, and failure behavior.
7. Record evidence with file paths, line references, commands, environment and observed output; do not infer functionality from names alone.

## Weighted scorecard (100 points)
| Category | Weight | What to verify |
|---|---:|---|
| Ingestion correctness and provenance | 20 | Source fidelity, chapter/workload origin, metadata, idempotency |
| Retrieval relevance and filtering | 20 | FTS5, reranking, scope filters, negative cases |
| Curator decision compatibility | 20 | Structured decisions, validity, conflicts, lifecycle, adapter fit |
| Reliability and maintainability | 15 | Tests, migrations, error recovery, observability |
| Security and governance | 15 | ACLs, secrets, retention, approval boundary |
| Performance and scalability | 10 | p50/p95 latency, corpus growth, update cost |
| **Total** | **100** | |

Score each category from 0 to its weight using verified evidence; report unknowns as **not evaluated**, not zero. Publish both verified score and assessment coverage. Do not issue a confident verdict with material unknowns.

## Compatibility matrix template
| Capability | Evidence | Status | Gap | Owner | Action |
|---|---|---|---|---|---|
| Structured ingestion output | Not inspected | UNKNOWN | TBD | Ingestion | Inspect |
| Provenance and source locations | Not inspected | UNKNOWN | TBD | Ingestion | Inspect |
| Context-filtered retrieval | Not inspected | UNKNOWN | TBD | Jester / Ingestion | Compare |
| Cross-encoder reranking | Not inspected | UNKNOWN | TBD | Jester / Ingestion | Benchmark |
| Decision status/expiry/revocation | Not inspected | UNKNOWN | TBD | Curator / memory owner | Define contract |
| Approved decision write interface | Not inspected | UNKNOWN | TBD | Jester / Curator | Decide ownership |
| Authorization isolation | Not inspected | UNKNOWN | TBD | AI Worklog | Verify |

Use statuses `PASS`, `PARTIAL`, `FAIL`, `UNKNOWN`, `NOT_APPLICABLE`.

## Integration test plan
- Ingest a fixture with two similar decisions for different services; retrieve only the scoped match.
- Preserve source document, chapter or workload reference through ingest and search.
- Re-ingest unchanged input; verify idempotency.
- Update and revoke a record; verify stale decisions are excluded.
- Inject conflicting and expired decisions; Curator must abstain.
- Simulate retrieval outage, malformed metadata and access denial.
- Benchmark p50/p95 retrieval and end-to-end decision latency with corpus sizes documented.
- Replay historical questions using time-appropriate evidence; report precision, false applications, abstentions and overrides.

## Risk matrix
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Scope leakage across services/environments | Unknown | High | Typed metadata filters and negative tests |
| Missing provenance | Unknown | High | Mandatory source IDs and integrity checks |
| Duplicate indexing/retrieval in two projects | Medium (hypothesis) | Medium | Inventory and choose single owner |
| Stale decisions applied | Unknown | High | Version, expiry, revocation, conflict checks |
| Incorrect confidence interpretation | Medium (hypothesis) | High | Calibrate against replay; separate retrieval and decision scores |
| Ingestion of secrets into searchable memory | Unknown | High | Redaction, ACLs, retention review |

Likelihoods are preliminary hypotheses, not findings.

## Remediation priorities
**P0:** Evidence provenance, scope isolation, approved-vs-observed distinction, safe failure and authorization boundaries.
**P1:** Stable adapter contracts, update/revocation behavior, ranking evaluation and integration tests.
**P2:** Decision fingerprints, drift monitoring, graph relationships, proactive clarification and historical replay tooling.

## Verdict rubric
- **READY FOR INTEGRATION:** Critical checks pass, contracts verified, tests and performance acceptable, no blocking gaps.
- **SUITABLE WITH MODIFICATIONS:** Core components reusable; specific, bounded P0/P1 changes identified.
- **SUBSTANTIAL REDESIGN REQUIRED:** Fundamental integrity, boundary or interface problems prevent safe reuse.

**Current verdict: NOT ASSESSED.** Requires repository access and test execution.

## Evidence capture template
For each claim record: requirement ID, repo commit, file:line or command, observed result, test fixture, PASS/PARTIAL/FAIL, risk, proposed change, owner and estimated effort.

## Open questions
Repository path and revision; output schema; Jester's implemented features versus roadmap; whether cross-encoders live in Jester or ingestion; ownership of approved decision persistence; dataset access and deletion semantics.
