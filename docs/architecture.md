# AI Curator — Technical Architecture
Version: 0.2 · Status: Proposed

## Responsibility boundaries
**Jester remembers. AI Curator decides. AI Worklog authorizes and executes.** Cursor is the initial client, not the system's architectural center.

## Component diagram
```mermaid
flowchart TB
    C[Cursor Agent] --> S[Curator Skill / MCP Adapter]
    S --> G[Decision Approval Gate]
    G --> X[Context + Question Classifier]
    X --> R[Decision Resolver]
    R --> J[Versioned Jester Adapter]
    J --> M[(Jester: FTS5 + Reranker + Memory)]
    M --> J
    J --> R
    R --> V[Scope, Freshness, Conflict + Risk Checks]
    V --> G
    G -->|Auto eligible| A[Return Answer]
    G -->|Confirm or Manual| O[Ask Operator]
    O --> L[Learning Candidate]
    H[Transcripts / Workloads / Incidents] --> E[Extraction + Deduplication]
    E --> L
    L --> P[Operator Knowledge Review]
    P -->|Approved| J
    W[AI Worklog Execution + Authorization] -.-> C
    G -.->|Never bypasses| W
```

## Runtime sequence
```mermaid
sequenceDiagram
    participant C as Cursor
    participant U as Curator
    participant J as Jester
    participant O as Operator
    C->>U: resolve(question, context, gate config)
    U->>J: search and fetch evidence
    J-->>U: candidates, scores, provenance
    U->>U: validate scope, conditions, risk, conflicts
    alt eligible and AUTO
      U-->>C: AUTO_APPLY + evidence
    else CONFIRM or MANUAL
      U-->>C: confirmation/options + evidence
      C->>O: ask operator
      O-->>C: decision
      C->>U: feedback/candidate
    else missing/conflicting/stale
      U-->>C: abstain; ask operator
    end
```

## Learning and governance
```mermaid
flowchart LR
    S[Sources] --> E[Extract]
    E --> N[Normalize + Fingerprint]
    N --> D[Deduplicate + Detect Conflicts]
    D --> V[Validate Provenance + Scope]
    V --> H[Human Review]
    H -->|Approve| P[Promote Versioned Decision]
    P --> J[(Jester Index)]
    P --> A[Audit Log]
    H -->|Reject| A
```

## Data and permissions
- Jester is the retrieval/index backend; Curator maintains decision semantics and lifecycle contracts.
- Define one canonical owner for approved records during implementation. Avoid two editable sources of truth.
- Runtime can retrieve decisions and append audit events, but cannot approve knowledge.
- Learning can create candidates; promotion requires explicit reviewer authorization.
- Worklog owns the execution permission boundary.
- Cross-encoder scores improve ranking but do not establish safe applicability.

## Advanced architecture extensions
- **Fingerprinting:** versioned context signatures for retrieval and duplicate detection.
- **Decision graph:** relational edges for dependencies, supersession, and conflicts.
- **Proactive preparation:** pre-resolve likely clarifications at workload initialization; no autonomous action authorization.
- **Drift monitor:** revalidate when repository, policy, or service facts change.
- **Operator profile:** curated scoped preferences assembled from approved records.
- **Replay engine:** frozen historical snapshots to measure precision and abstention before enabling more autonomy.

## Failure modes
Jester timeout → normal operator question. Missing evidence → abstain. Conflicting records → ask operator. Invalid gate config → confirm. Stale decision → suspend auto-apply. Policy block → defer to authoritative execution controls.

## Implementation stages
1. Verify Jester APIs, define contracts, and manually seed approved decisions.
2. Build MCP resolver and Worklog gate configuration.
3. Add candidate extraction and review.
4. Add fingerprint/graph/drift/pre-resolution.
5. Add replay, calibrated evaluation, and controlled autonomy.

## Open integration decisions
Exact Jester API and persistence ownership, Cursor hook mechanics, Worklog config precedence, review UX, and audit retention remain to be verified against existing code.
