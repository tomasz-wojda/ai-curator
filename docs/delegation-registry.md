# Operator guidance and delegation registry

**v0.6 design.** Use one local operator service with a separate store and authenticated administration channel. Deliver it with AI Curator. The runtime has a read and validation interface only. Agents, ticket tools, transcripts and memory indexes cannot issue grants. Keep the service under an operating-system identity distinct from the worker. If the deployment cannot isolate administration, automatic selection stays disabled.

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

## Precedence and failure

Mandatory safety rules and current operator constraints override all preferences. A narrower scope never silently wins a contradiction. Multiple incompatible matches yield conflict. Equivalent duplicates require confirmation. Absence, expiry, revocation or forced confirmation leaves an otherwise independently supported proposal eligible for confirmation. Unavailable mandatory authority yields fallback. Clock uncertainty prevents consumption.

An accepted choice answers one question. It grants no EXECUTE transition, external effect, Worklog resolution or authority to change the register. Revocation cannot undo a choice already consumed. Invalidate dependent pending operations and re-evaluate them under current policy.

## Recovery and acceptance

Maintain a protected monotonic revision record separate from ordinary runtime backups. Restore into quarantine. Compare the latest trusted revision and revocation history before enabling reads for automatic decisions. If freshness cannot be established, require fresh approval. Concurrent editors must refresh after a rejected stale write.

Prove separate identities, denied agent administration, confirmation-only discovery, conflicting rules, duplicate consumption, changed scope, inclusive and exclusive time boundaries, lost receipt, concurrent revocation, stale backup and emergency disablement. The [release gates](operations.md#evaluation) require a positive no-prompt control and a negative control.
