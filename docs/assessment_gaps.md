# AI Curator gap assessment

**v0.3 • documentation review and verification backlog**

The [integration plan](integration-plan.md) addresses the earlier ambiguity about system ownership. The pilot now has a defined advisory contract. Its main unresolved risks are evidence attribution, consistency between live and indexed state, and runtime compatibility.

The original gap review, qualitative maturity estimates and proposed file tree remain in Git at `e5f1853` under `docs/assessment_gaps.md`. The table below tracks the findings against the current scope. Design decisions do not constitute passing tests.

## P0 findings

| Original concern | Current design decision | Evidence still needed |
|---|---|---|
| Decision persistence | Worklog owns ticket decisions. No reusable registry in the pilot | Compare both state runtimes and verify no state writes |
| Applicability | One workspace, ticket and decision. Require scope support for proposals | Isolate identical ticket keys across workspaces and test missing scope |
| Risk classification | Only reversible informational choices qualify for confirmation. Sensitive choices stay manual | Exercise production, permission, destructive and ambiguous questions |
| Conflict resolution | [Ordered outcomes](specification.md#resolution-order) handle competing signals and changed state | Test duplicate IDs, stale contradictions and failed rechecks |
| Retrieval ownership | Use the ingester ticket CLI. The v0.2 Jester dependency is retired from the pilot | Verify deployed JAR, ticket association and citation fidelity |
| Worklog integration | Read state show. Vault governs mode, write approval and sync exceptions | Confirm no duplicate recording or gate bypass in a host session |
| Trust | Verify provenance and reject untrusted instructions. Resolved history grants no permission | Test forged approval text, foreign sources and redaction |
| Automation | Every response needs operator involvement | Assert no automatic outcomes or side effects on all branches |

## P1 findings

| Area | Remaining work before rollout |
|---|---|
| Schemas and errors | Capture real redacted v1 and v2 examples. Verify missing version, required timestamps, optional decision fields and unsupported versions |
| Host integration | Test explicit invocation and source attribution under each Vault mode. Check native Windows and Bash path mapping where applicable |
| Reliability | Establish process timeout and output limits from disposable runs. Check interrupted reads and malformed output |
| Privacy and audit | Verify only safe locators reach the operator. Inspect host retention and ensure raw snippets do not enter diagnostics |
| Evaluation | Label synthetic cases and measure unsupported proposals, corrections, citation accuracy and latency. Agree on operational thresholds before wider use |

## Earlier inconsistencies

- The [request example](integration-plan.md#version-1-advisory-request-and-response) includes correlation, repository, environment and workflow. An unknown environment is explicit.
- Worklog owns open, resolved and superseded decisions. The pilot introduces no additional lifecycle states or persistent approval flags.
- Ingestion, retrieval and ranking remain with ai-memory-ingester. The [source review](ai-memory-ingestion-assessment.md) distinguishes available code from untested runtime behavior.
- No configuration can weaken a mandatory policy. The agent invokes Curator explicitly. Automatic resolution remains unavailable throughout the pilot.

## Delivery decisions

Follow the [staged plan](integration-plan.md#delivery-and-acceptance). Start with contract capture, then test the resolver offline, verify the live read path and pilot the host interaction. Any unauthorized action, cross-workspace disclosure or untraceable recommendation blocks expansion. Disable the caller integration if observed.

Reusable learning, revocation, MCP registration, historical replay and autonomy have separate prerequisites. Revisit the [deferred design](design.md#deferred-design) before adding them. No implementation or upstream changes are part of this documentation revision.
