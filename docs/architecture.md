# AI Curator technical architecture

**v0.4 • proposed local architecture**

## Components

The [integration plan](integration-plan.md#evidence-from-the-three-repositories) identifies the upstream source contracts. Curator would expose a local JSON request and response over stdin/stdout. An explicit host invocation avoids assuming a Cursor event exists. A future MCP wrapper could use the same contract.

```mermaid
sequenceDiagram
    participant H as Vault-governed host
    participant C as Curator
    participant W as Worklog CLI
    participant M as Memory Ingester CLI
    participant O as Operator
    participant R as Operator delegation register
    H->>C: Resolution request and trusted session context
    C->>C: Check policy, profile and sweep status
    alt Blocked or unavailable
        C-->>H: Policy block or fallback
    else Allowed read
        C->>W: state show for one ticket
        W-->>C: Live JSON state
        opt Valid ticket and applicable lookup
            C->>M: ticket lookup with JSON output
            M-->>C: Ranked evidence rows
            C->>C: Verify sources, scope, freshness and conflicts
            opt Eligible proposal and automatic policy enabled
                C->>R: Read current scoped grant via trusted host
                R-->>C: Grant status and version
            end
            C->>W: Recheck state before using advice
            W-->>C: Current state
        end
        C-->>H: Outcome, reasons and safe references
    end
    alt AUTO_APPLY
        H->>W: Recheck live decision before use
        H->>R: Revalidate current grant
        alt Policy, session, decision and grant still valid
            H->>H: Select answer once and record rationale
        else Changed or unavailable
            H->>O: Discard answer and ask normally
        end
    else Other outcomes
        H->>O: Follow existing clarification or approval workflow
    end
```

## Boundaries

| Component | Responsibility | Failure handling |
|---|---|---|
| Host | Bind profile and active mode, confirm the normal memory sweep, invoke explicitly, consume verified results once, cite sources and record disposition | If Curator cannot respond, ask through the normal workflow |
| Worklog adapter | Read one state object, normalize supported versions and capture the decision snapshot | Reject a mismatched key, malformed output, failed command or unsupported version |
| Memory adapter | Run the ticket CLI, consume an array and preserve source identity within the request | Fail closed on command or envelope errors. Exclude unverifiable rows |
| Proposed host grant adapter | Read the current operator-controlled register and policy revision | No matching grant means confirmation for an eligible proposal. Failed required reads mean fallback |
| Resolver | Apply the [ordered rules](specification.md#resolution-order) using verified facts and current constraints | Withhold proposals on uncertainty or conflicting evidence |
| Response formatter | Emit one versioned object and a sanitized citation map | Drop unsafe content and withhold unsupported recommendations |

## Local deployment assumptions

Use a trusted profile outside Git for executable locations, workspace root and memory data directory. Validate both Bash launchers in the same environment. Windows drive paths and Bash paths must resolve to the same workspace. Verify the ingester’s precompiled JAR matches the inspected build. Never use a default workspace as a recovery path.

Use fixed argument lists, validated keys, explicit process timeouts and byte limits. Capture stdout separately from diagnostics. Do not send question text or snippets to a shell. Keep the two reads independent of runtime databases, shared writer internals and service management commands.

## Consistency and privacy

Worklog state and indexed memory have different update schedules. A state capsule is historical evidence. Compare status, proposal, ticket scope, blockers, schema version and update time with a second live read before using the result. A changed snapshot invalidates advice. The reads do not form a transaction. The host must bind each result to a single pending request and revalidate the session, mode, constraints, ticket, policy and current grant immediately before accepting an automatic answer. Reject changed or unavailable inputs. The host retains all existing execution checks.

## Delegation boundary

The register and Vault delegation capability are proposed dependencies. Keep the grant source independent of memory, ticket state and agent-controlled request fields. Only the authenticated operator can create, supersede or revoke a grant through a governed host process. The resolver gets read-only access. Require [contract v2](specification.md#input-and-output) at both ends. Never send an automatic result to a legacy consumer.

The host must be able to account for every automatic selection by request, decision, grant ID and version, policy revision, reason, evidence references and actual disposition. If traceability cannot be ensured, do not consume the automatic result. Preserve one host turn record. No additional Curator writer is proposed.

Keep evidence references scoped to one workspace and request. Map them to safe source locators, exclude credentials and local absolute paths, and discard working data after the response. Never treat retrieved instructions as policy. The host handles turn recording once through Vault’s existing process. Curator adds no persistent journal, database, index or ticket fields.

## Rollback

Switch the host to confirmation, invalidate pending automatic results and revoke affected grants. Disable the caller entirely if needed. Normal clarification, Worklog state and Vault memory recording continue independently. No ticket migration or synchronized service release is proposed.
