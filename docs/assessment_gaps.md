# AI Curator gap assessment

**v0.4 • documentation review and verification backlog**

The [integration plan](integration-plan.md) addresses the earlier ambiguity about system ownership. The pilot now has a defined resolution contract with mandatory automatic-path coverage. Its main unresolved risks are evidence attribution, consistency between live and indexed state, and runtime compatibility.

The original gap review, qualitative maturity estimates and proposed file tree remain in Git at `e5f1853` under `docs/assessment_gaps.md`. The table below tracks the findings against the current scope. Design decisions do not constitute passing tests.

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
- No configuration can weaken a mandatory policy. The agent invokes Curator explicitly. The initial release includes automatic resolution. Current Vault permission and the trusted grant interface remain unverified.

## Delivery decisions

Follow the [staged plan](integration-plan.md#delivery-and-acceptance). Start with contract capture, then test the resolver offline, verify the live read path and pilot the host interaction. Any unauthorized action, cross-workspace disclosure or untraceable recommendation blocks expansion. Disable the caller integration if observed.

A live automatic trial is blocked until the host can verify a permitted intent and mode, authenticated grant source, immediate revocation, traceability and time-correct replay. A successful confirmation-only pilot cannot close this gap. See [Phase 4](implementation-plan.md#phase-4--pilot-with-vault).

Reusable learning, broad cross-ticket policies and MCP registration remain separate proposals. Revisit the [deferred design](design.md#deferred-design) before adding them. No implementation or upstream changes are part of this documentation revision.
