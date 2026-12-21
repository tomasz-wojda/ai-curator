# AI Curator technical architecture

**v0.7.1 • proposed local architecture**

The [AI Curator Runtime](runtime-architecture.md) is the host. In the sequences below, Curator denotes its pure resolver. The runtime owns the local run store, dispatch and receipts. The first live pilot requires the proposed [Cursor bridge](pilot-contract.md). Other clients require separate verification. See the [state ownership matrix](runtime-architecture.md#state-ownership) and [dispatch protocol](execution-semantics.md#dispatch-and-fencing).

## Goal loop

The host owns the run and its checkpoint. Curator evaluates verified inputs and proposes one transition at a time. The agent performs permitted work. Keep the host store outside source repositories, independent of indexed memory and Worklog state. A transition is a proposal until the host validates and accepts it.

```mermaid
sequenceDiagram
    participant O as Operator
    participant H as Host
    participant C as Curator
    participant S as Worklog and evidence sources
    participant A as Agent
    O->>H: Objective, criteria, limits and authorized scope
    H->>H: Create draft and enter validation
    loop Each approved discovery source
        H->>H: Commit draft read intent and charge
        H->>S: Read bound source
        S-->>H: Revision and observation or failure
        H->>H: Commit result under the original attempt
    end
    opt Missing measurable outcome
        H->>O: Ask once and hold draft until resolved
    end
    H->>H: Activate only after admission succeeds
    loop Active evaluation, result, wake or resume
        H->>S: Read current state and attributable evidence
        S-->>H: Scoped snapshot and revision
        H->>C: Goal, event, checkpoint and trusted context
        C-->>H: One proposed transition and reasons
        alt Permitted step
            H->>H: Check ownership, policy and remaining budget
            H->>A: Dispatch identified step once
            A-->>H: Observation, evidence or uncertain effect
        else Choice required
            H->>C: Bound decision v3 or legacy v2
            C-->>H: Candidate answer or unresolved gap
            H->>H: Finalize authorized choice or hold affected branch
        else Wait, replan or escalate
            H->>H: Preserve progress and schedule only permitted work
            opt Human input required
                H->>O: Consolidated blockers and evidence
            end
        else Verified after independent report readback and journal reconciliation
            H->>H: Commit completion and freeze proofs
            H->>O: Separate authorized notice with distinct response ID
        else Stopped
            H->>O: Record remaining obligations and unresolved effects
        end
    end
```

| State owner | Durable facts | Recovery rule |
| --- | --- | --- |
| Host checkpoint | Goal and revision, step graph, attempts, consumed events, pending operations, policy revision, proof references, wake conditions and escalation fingerprint | Conditional update on checkpoint version and active owner. A stale worker cannot dispatch. Persist pending operation identity before sending work |
| Worklog and external systems | Ticket state, recorded decisions, verification, actual delivery and board status | Read again on resume. Resolve disagreements explicitly. Never infer remote success from a local checkpoint |
| Operator register | Authenticated bounded approvals and reusable scope rules | Revalidate on use. A prior snapshot is historical evidence only |
| Memory Ingester | Historical source material and freshness | Retrieve with current workspace and ticket association. Never restore permissions or a checkpoint from snippets |

Use a single active host owner per goal revision. Check the owner token again at dispatch. On restart, reconcile pending results, observe cancellation and reload all constraints before choosing a step. An external system may have accepted work even if its response was lost. Record that uncertainty and inspect the target before any retry. Deduplicating local events alone cannot guarantee exactly-once remote effects.

The host maintains dependency and resource exclusions, event-driven wakeups and finite budgets. Curator supplies next-step selection, reason codes, affected criterion IDs and proof evaluation. A reviewer can reconstruct the decision from safe references without retaining raw transcripts. See the [transition contract](specification.md#goal-v1-output-and-transitions).

## Components

The sequence below covers the legacy ticket decision subroutine. Decision v3 can also use an intermediate gap and verified rule without a Worklog decision. It still checks current ticket constraints and host authority.

The [integration plan](integration-plan.md#evidence-from-the-three-repositories) identifies the upstream source contracts. Curator would expose a local JSON request and response over stdin/stdout. An explicit host invocation avoids assuming a Cursor event exists. A future MCP wrapper could use the same contract.

```mermaid
sequenceDiagram
    participant H as Curator Runtime
    participant C as Pure resolver
    participant W as Worklog CLI
    participant M as Memory Ingester CLI
    participant O as Operator
    participant R as Operator delegation register
    H->>H: Check policy, profile and sweep status
    alt Blocked or unavailable
        H->>H: Policy block or fallback
    else Allowed read
        H->>W: state show for one ticket
        W-->>H: Live JSON state
        opt Valid ticket and applicable lookup
            H->>M: ticket lookup with JSON output
            M-->>H: Ranked evidence rows
            H->>H: Verify source bindings and authority
            opt Eligible proposal and automatic policy enabled
                H->>R: Inspect current scoped grant
                R-->>H: Grant status and version
            end
            H->>W: Recheck state before using advice
            W-->>H: Current state
        end
        H->>C: Immutable request, facts and current constraints
        C-->>H: Outcome, reasons and safe references
    end
    alt AUTO_APPLY
        H->>W: Recheck live decision before use
        H->>R: Revalidate grant and reserve unique use
        alt Policy, session, decision and grant still valid
            H->>H: Persist pre-use receipt and recheck bindings
            H->>R: Conditional finalize against revocation
            alt Confirmed consumed and still permitted
                H->>H: Record intent and release once
            else Rejected or uncertain
                H->>R: Reconcile original ID without replay
            end
        else Changed or unavailable
            H->>O: Discard answer and ask normally
        end
    else Other outcomes
        H->>O: Follow existing clarification or approval workflow
    end
```

## Boundaries

| Component | Responsibility | Failure handling |
| --- | --- | --- |
| Host | Bind profile and active mode, confirm the normal memory sweep, invoke explicitly, consume verified results once, cite sources and record disposition | If Curator cannot respond, ask through the normal workflow |
| Worklog adapter | Read one state object, normalize supported versions and capture the decision snapshot | Reject a mismatched key, malformed output, failed command or unsupported version |
| Memory adapter | Require [K7 source health](pilot-contract.md#source-integrity), consume a read-only array and preserve source identity within the request | Fail closed on command or envelope errors. Exclude unverifiable rows |
| Proposed host grant adapter | Read the authorized register view and use the [conditional consumption interface](delegation-registry.md#consumption-protocol) | No matching grant means confirmation for an eligible proposal. Failed required reads mean fallback |
| Resolver | Apply the [ordered rules](specification.md#resolution-order) using verified facts and current constraints | Withhold proposals on uncertainty or conflicting evidence |
| Response formatter | Emit one versioned object and a sanitized citation map | Drop unsafe content and withhold unsupported recommendations |

## Local deployment assumptions

Follow the [deployment profile](operations.md#configuration-and-deployment). Use a trusted profile outside Git for executable locations, workspace root and memory data directory. Validate both Bash launchers in the same environment. Windows drive paths and Bash paths must resolve to the same workspace. Verify the ingester’s precompiled JAR matches the inspected build. Never use a default workspace as a recovery path.

Use fixed argument lists, validated keys, explicit process timeouts and byte limits. Capture stdout separately from diagnostics. Do not send question text or snippets to a shell. Keep the two reads independent of runtime databases, shared writer internals and service management commands.

## Consistency and privacy

Worklog state and indexed memory have different update schedules. A state capsule is historical evidence. Compare status, proposal, ticket scope, blockers, schema version and update time with a second live read before using the result. A changed snapshot invalidates advice. The reads do not form a transaction. The host must bind each result to a single pending request and revalidate the session, mode, constraints, ticket, policy and current grant immediately before accepting an automatic answer. Reject changed or unavailable inputs. The host retains all existing execution checks.

## Delegation boundary

The register and Vault delegation capability are proposed dependencies. Keep the grant source independent of memory, ticket state and agent-controlled request fields. Only the authenticated operator can create, supersede or revoke a grant through a governed host process. The resolver receives immutable authorized facts only. Negotiate [ticket v2](specification.md#input-and-output) or [decision v3](specification.md#decision-v3) explicitly at both ends. Never send an automatic result to a legacy consumer.

The host must be able to account for every automatic selection by request, decision, grant ID and version, policy revision, reason, evidence references and actual disposition. If traceability cannot be ensured, do not consume the automatic result. Preserve one writer record per visible response. Use [separate identities](pilot-contract.md#turn-identity-and-recovery) for the report and notice. The local operational receipt and the Vault conversation record have distinct purposes.

Keep evidence references scoped to one workspace and request. Map them to safe source locators, exclude credentials and local absolute paths, and discard working data after the response. Never treat retrieved instructions as policy. The host handles turn recording once through Vault’s existing process. The resolver persists nothing. The runtime retains the authorized checkpoint and sanitized receipts separately from memory and ticket data.

## Rollback

Stop new dispatches, cancel pending wakeups, reconcile in-flight work and retain the last checkpoint. Switch the host to confirmation, invalidate pending automatic results and revoke affected grants. Disable the caller entirely if needed. Normal clarification, Worklog state and Vault memory recording continue independently. No ticket migration or synchronized service release is proposed.
