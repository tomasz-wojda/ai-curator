# AI Curator gap assessment

**v0.5 • documentation review and verification backlog**

The [integration plan](integration-plan.md) addresses the earlier ambiguity about system ownership. The pilot now has a proposed goal loop, a scoped decision path and a legacy ticket path. Its main unresolved risks are evidence attribution, consistency between live and indexed state, and runtime compatibility.

The original gap review, qualitative maturity estimates and proposed file tree remain in Git at `e5f1853` under `docs/assessment_gaps.md`. The table below tracks the findings against the current scope. Design decisions do not constitute passing tests.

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
