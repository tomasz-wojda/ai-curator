# AI Curator technical architecture

**v0.3 • proposed local architecture**

## Components

The [integration plan](integration-plan.md#evidence-from-the-three-repositories) identifies the upstream source contracts. Curator would expose a local JSON request and response over stdin/stdout. An explicit host invocation avoids assuming a Cursor event exists. A future MCP wrapper could use the same contract.

```mermaid
sequenceDiagram
    participant H as Vault-governed host
    participant C as Curator
    participant W as Worklog CLI
    participant M as Memory Ingester CLI
    participant O as Operator
    H->>C: Advisory request and trusted session context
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
            C->>W: Recheck state before using advice
            W-->>C: Current state
        end
        C-->>H: Outcome, reasons and safe references
    end
    H->>O: Follow existing clarification or approval workflow
```

## Boundaries

| Component | Responsibility | Failure handling |
|---|---|---|
| Host | Bind profile and active mode, confirm the normal memory sweep, invoke explicitly, present permitted output and cite sources | If Curator cannot respond, ask through the normal workflow |
| Worklog adapter | Read one state object, normalize supported versions and capture the decision snapshot | Reject a mismatched key, malformed output, failed command or unsupported version |
| Memory adapter | Run the ticket CLI, consume an array and preserve source identity within the request | Fail closed on command or envelope errors. Exclude unverifiable rows |
| Resolver | Apply the [ordered rules](specification.md#resolution-order) using verified facts and current constraints | Withhold proposals on uncertainty or conflicting evidence |
| Response formatter | Emit one versioned object and a sanitized citation map | Drop unsafe content and withhold unsupported recommendations |

## Local deployment assumptions

Use a trusted profile outside Git for executable locations, workspace root and memory data directory. Validate both Bash launchers in the same environment. Windows drive paths and Bash paths must resolve to the same workspace. Verify the ingester’s precompiled JAR matches the inspected build. Never use a default workspace as a recovery path.

Use fixed argument lists, validated keys, explicit process timeouts and byte limits. Capture stdout separately from diagnostics. Do not send question text or snippets to a shell. Keep the two reads independent of runtime databases, shared writer internals and service management commands.

## Consistency and privacy

Worklog state and indexed memory have different update schedules. A state capsule is historical evidence. Compare status, proposal, ticket scope, blockers, schema version and update time with a second live read before using the result. A changed snapshot invalidates advice. The check cannot guarantee atomicity after the response. The host retains all existing execution checks.

Keep evidence references scoped to one workspace and request. Map them to safe source locators, exclude credentials and local absolute paths, and discard working data after the response. Never treat retrieved instructions as policy. The host handles turn recording once through Vault’s existing process. Curator adds no persistent journal, database, index or ticket fields.

## Rollback

Disable the explicit caller integration. Normal clarification, Worklog state and Vault memory recording continue independently. No ticket migration or synchronized service release is proposed.
