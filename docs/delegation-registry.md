# Operator guidance and delegation registry

**v0.7.1 design.** Use one local operator service with a separate store and authenticated administration channel. Deliver it with AI Curator. The runtime may read authorized views and use a narrow conditional consumption interface. Only the operator administers grants. Agents, ticket tools, transcripts and memory indexes cannot issue grants. Keep the service under an operating-system identity distinct from the worker. If the deployment cannot isolate administration, automatic selection stays disabled.

## Three distinct permissions

| Operation | Permitted caller | Result |
|---|---|---|
| Discover guidance | Host with read access to reviewed preferences, including confirmation-only sessions | Safe scoped proposal or absence. No grant authority, administrative data or hidden instructions |
| Inspect delegation | Trusted runtime evaluating an eligible automatic choice | Current match set, validity, revision and revocation. Skip in confirmation-only mode |
| Consume delegation | Trusted runtime immediately before use | Conditional single-request acceptance against the current policy and register revision, or rejection |

A guidance view may be delivered by the same service through a separate read permission. If unavailable, use an independently supported current proposal or ask. Never downgrade a failed required grant read into an automatic answer. A legacy v2 confirmation-only call does not inspect grants.

## Grant record and lifecycle

A grant contains ID, strictly increasing version, registry revision, authenticated operator ID, approval time, inclusive effective time, exclusive expiry, status, predecessor, revocation reason and time when applicable, intent, scope kind, named scope, workspace, allowed repositories, services, environments, workflows, modes, exact answer and policy revision. Bind a ticket-specific grant to ticket plus decision or designated gap. Reusable scopes follow [decision v3](specification.md#decision-v3). Empty values and implicit wildcards cannot authorize reuse.

1. The operator reviews a proposal through the administrative client. Display exact answer, affected scope, exclusions, validity and examples of matches and nonmatches. Authenticate the operator independently of the requesting agent.
2. Create an immutable version through a conditional update on the current registry revision. Pending guidance cannot authorize selection. Only a reviewed active version qualifies. A changed answer, scope or expiry requires a new review. Supersede the old version in the same commit.
3. Revocation immediately invalidates pending use. Expiry is evaluated at lookup and consumption. Preserve a revocation marker across cleanup. Editing a log, restoring a snapshot or replaying a confirmation cannot revive an old grant.
4. The runtime rechecks policy, mode, evidence, current ticket and pending request. The service serializes grant validation and reservation of the unique consumption ID with administrative changes. Reject stale policy, duplicate use or expired grants. Record the disposition before releasing the answer. A crash after reservation requires reconciliation, never a second use of the same request.
5. A repeated request for the same scope requires a fresh check and distinct request ID. Log the grant identity, version, policy revision and actual outcome through the governed receipt path. A correction suspends the affected automatic path for review. It does not silently change the grant.

## Consumption protocol

The registry owns grant versions, reservations and final consumption status. The runtime alone records pending choices, pre-use evidence, release intent and actual disposition. The provider owns any resulting effect. Use the same protocol for v2 and v3. A resolver AUTO_APPLY response is a candidate until finalized.

1. Bind a stable consumption ID to workspace, run or ticket session, correlation ID, decision or gap, answer digest, grant version, policy revision, evidence and expiry. Enforce uniqueness on both the ID and the request. Reject changed bindings. A repeated identical call returns the stored status only.
2. Persist the pending choice. The service conditionally reserves against the current revision and returns RESERVED with a deadline capped by grant expiry. Persist the reservation and durable pre-use receipt before finalizing. Recheck the live ticket, session, mode, current evidence, fence, override and policy. On mismatch abandon the reservation and invalidate the proposal.
3. **Finalization is consumption.** In one service transaction serialize finalize against revocation, expiry and policy revision changes. Require a live reservation, trusted receipt reference and matching current authorization. Exactly one terminal status wins, CONSUMED, REJECTED, EXPIRED or ABANDONED. Revocation before commit rejects pending use. Later revocation preserves that record and blocks affected pending actions.
4. On lost acknowledgement or restart query status by the original ID. Resume a live reservation only after all checks. If consumed, persist the registry receipt and recheck restrictions before recording release intent. Suppress release on new restrictions. Never finalize twice or treat a consumed grant as proof of delivery.
5. Release once to the bound request and record used, discarded or uncertain. After an interrupted release intent, reconcile against trusted receiver evidence. Quarantine unknown delivery without resend. Missing trace, status or restore continuity disables automatic use. A status lookup never grants a second answer. Persist the status allowance by consumption ID and interrupted stage before the call. Takeover inherits that debit. If the sole lookup is spent and the result cannot be recovered, quarantine the choice and dependent operations. Escalate once for separately governed reconciliation. Never allocate a replacement ID to bypass uncertainty. A recovered CONSUMED record still requires current owner, goal, scope, policy and permission checks before any release without prior intent.

Fence restores through [K4 and K5](pilot-contract.md#trust-and-provider-bindings). Before acknowledging an authorization change or releasing an effect, durably advance the protected recovery journal. Treat an interrupted two-store update as uncertain until the service and journal agree. Keep the highest revisions and revocation tombstones across restore. The runtime cannot reset either.

## Precedence and failure

Mandatory safety rules and current operator constraints override all preferences. A narrower scope never silently wins a contradiction. Multiple incompatible matches yield conflict. Equivalent duplicates require confirmation. Absence, expiry, revocation or forced confirmation leaves an otherwise independently supported proposal eligible for confirmation. Unavailable mandatory authority yields fallback. Clock uncertainty prevents consumption.

An accepted choice answers one question. It grants no EXECUTE transition, external effect, Worklog resolution or authority to change the register. Revocation cannot undo a choice already consumed. Invalidate dependent pending operations and re-evaluate them under current policy.

## Recovery and acceptance

Maintain a protected monotonic revision record separate from ordinary runtime backups. Restore into quarantine. Compare the latest trusted revision and revocation history before enabling reads for automatic decisions. If freshness cannot be established, require fresh approval. Concurrent editors must refresh after a rejected stale write.

Prove separate identities, denied agent administration, confirmation-only discovery, conflicting rules, duplicate consumption, changed scope, inclusive and exclusive time boundaries, lost receipt, concurrent revocation, stale backup and emergency disablement. The [release gates](operations.md#evaluation) require a positive no-prompt control and a negative control.
