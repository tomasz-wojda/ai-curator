# AI Curator

AI Curator is a proposed local advisor for agents working on tickets. Before asking the operator a clarification question, the agent can check the current Worklog decision against evidence from Memory Ingester. Curator would explain a discrepancy or present an existing proposal for confirmation.

**Documentation only.** No Curator executable, installed skill, MCP server or integration test suite exists yet.

## How a clarification would work

```mermaid
flowchart TD
    A["Agent asks Curator about one ticket decision"] --> B{"Do Vault rules and session checks allow a lookup?"}
    B -->|No| C["Agent follows the existing Vault workflow"]
    B -->|Yes| D["Curator reads the live decision from Worklog"]
    D -->|Open decision| E["Curator retrieves ticket evidence from Memory Ingester"]
    D -->|No matching open decision| F["Agent asks without suggesting an answer"]
    E --> G["Curator checks scope, freshness and conflicts, then rereads Worklog"]
    G -->|Sources disagree or state changed| H["Agent explains the discrepancy"]
    G -->|Insufficient evidence or manual review needed| F
    G -->|Safe, supported proposal| I["Agent cites the existing proposal and asks for confirmation"]
    C --> J["Operator decides"]
    F --> J
    H --> J
    I --> J
```

For example, if Worklog proposes staging but a newer ticket message explicitly rules it out, the agent shows both sources and asks which test environment to use. If a lookup fails, the agent asks the usual question without relying on Curator.

See the [architecture sequence diagram](docs/architecture.md#components) for the individual calls and the [resolution rules](docs/specification.md#resolution-order) for which outcome takes precedence.

## How it fits

| Project | Responsibility |
|---|---|
| ai-vault | Agent behavior, modes, Write Gate, memory synchronization and turn recording policy |
| ai-worklog-framework | Live ticket state, decision commands and operator tooling |
| ai-memory-ingester | Ingestion, indexing, retrieval, ranking and freshness signals |
| ai-curator | Proposed scope and conflict checks, source references and advisory outcomes |

The pilot leaves every decision with the operator. Curator cannot change a ticket, authorize a write or turn a past answer into a reusable approval.

Start with the [documentation guide](docs/README.md), [integration plan](docs/integration-plan.md) and [functional specification](docs/specification.md).
