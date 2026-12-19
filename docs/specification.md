# AI Curator — Functional Specification
Version: 0.2 · Status: Proposed

## Core functional requirements
| ID | Requirement |
|---|---|
| FR-01 | Accept question, workload context, repository, environment, workflow, and correlation ID. |
| FR-02 | Classify question category, intent, risk, and authorization sensitivity. |
| FR-03 | Retrieve candidates through a versioned Jester adapter, with evidence references. |
| FR-04 | Validate decision status, scope, conditions, freshness, and dependency links. |
| FR-05 | Detect contradictions, supersession, revocation, and missing context. |
| FR-06 | Resolve to AUTO_APPLY, CONFIRM_REQUIRED, MANUAL_REQUIRED, NO_MATCH, CONFLICT, POLICY_BLOCK, or FALLBACK. |
| FR-07 | Enforce autonomy mode and `force_confirmation` independently of execution permissions. |
| FR-08 | Capture operator answers as unapproved learning candidates with provenance. |
| FR-09 | Support review, approve, reject, supersede, revoke, and expiry workflows. |
| FR-10 | Record decision evidence, configuration source, outcome, operator feedback, and version. |
| FR-11 | Support contextual fingerprints and decision relationships. |
| FR-12 | Detect drift and suspend stale auto-decisions. |
| FR-13 | Offer proactive, non-binding pre-resolution at workload start. |
| FR-14 | Replay historical questions using time-correct knowledge snapshots. |
| FR-15 | Produce category/risk-segmented reliability and latency statistics. |

## Decision gate configuration
```yaml
ai_curator:
  enabled: true
  decision_gate:
    mode: confirm                 # auto | confirm | manual
    force_confirmation: false
    max_auto_risk: low
    require_approved_decisions: true
    stop_on_conflict: true
    audit_all_decisions: true
```
Absent or invalid configuration defaults to confirmation. Mandatory policy cannot be weakened by configuration.

## Resolution contract (illustrative)
```json
{
  "question_id": "q-123",
  "question": "Which repository owns this change?",
  "context": {
    "workload_id": "WL-123",
    "domain": "infrastructure",
    "environment": "development"
  }
}
```
```json
{
  "question_id": "q-123",
  "outcome": "CONFIRM_REQUIRED",
  "recommended_answer": "Select the repository that owns the affected component.",
  "decision_id": "dec-001",
  "decision_version": 2,
  "evidence_ids": ["ev-001"],
  "risk": "low",
  "requires_operator_confirmation": true
}
```
Values are examples, not learned operator preferences.

## Minimum decision record
`id`, `version`, `status`, `canonical_question`, `answer`, `category`, `scope`, `conditions`, `risk`, `source_evidence`, `approved_by`, `approved_at`, `effective_from`, `expires_at`, `supersedes`, `dependencies`, `created_at`.

## Jester adapter contract (proposed, not verified)
- `search(query, filters, top_k) -> candidate records + evidence IDs + retrieval scores`
- `fetch_evidence(ids) -> source references and excerpts`
- `index_approved_decision(record) -> index/version acknowledgment`
- `health() -> availability and supported capabilities`
Jester must support stable IDs, provenance, filtering by approval/scope where possible, and error reporting. If missing, Curator may post-filter; it must not assume Jester's current API has these functions.

## Decision algorithm
1. Check policy and current approval constraints.
2. Normalize and classify the question and context.
3. Retrieve candidates from Jester; optionally rerank.
4. Filter status, scope, validity, conditions, dependencies.
5. Detect conflicts and assess evidence independently from similarity.
6. Apply effective autonomy mode and risk ceiling.
7. Return an auditable outcome; never infer execution authorization.
8. On operator response, record feedback or a candidate, without automatic promotion.

## Security requirements
No secrets in indexed records; least privilege for runtime and learning; authenticated mutation and review; untrusted transcript isolation; immutable audit events; explicit authorization for external writes. High-impact and destructive operations must use the existing framework approval mechanisms.

## Acceptance tests
- Equivalent low-risk questions reuse an approved in-scope decision.
- Similar wording in another repository does not auto-apply.
- Unapproved, revoked, expired, and conflicted records abstain.
- `force_confirmation` overrides `auto`.
- Current-instance confirmation does not create reusable approval.
- A historical deployment approval never grants a new deployment.
- Jester outage falls back to normal operator clarification.
- Drift triggers remove stale decisions from autonomous eligibility.
- Replay excludes decisions not yet approved at the simulated time.
- Every auto-answer has a traceable decision version and evidence.
- Confidence metrics distinguish scores from empirically calibrated reliability.

## Proposed stack
Python 3.12+, Pydantic, MCP SDK, pytest; optional FastAPI for HTTP; Jester's existing SQLite FTS5 and cross-encoder retrieval via adapter. No additional vector store or database by default.
