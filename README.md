# AI Curator

AI Curator is a proposed local advisor for agents working on tickets. Before asking the operator a clarification question, the agent can check the current Worklog decision against evidence from Memory Ingester. Curator would explain a discrepancy or present an existing proposal for confirmation.

**Documentation only.** No Curator executable, installed skill, MCP server or integration test suite exists yet.

## How it fits

| Project | Responsibility |
|---|---|
| ai-vault | Agent behavior, modes, Write Gate, memory synchronization and turn recording policy |
| ai-worklog-framework | Live ticket state, decision commands and operator tooling |
| ai-memory-ingester | Ingestion, indexing, retrieval, ranking and freshness signals |
| ai-curator | Proposed scope and conflict checks, source references and advisory outcomes |

The pilot leaves every decision with the operator. Curator cannot change a ticket, authorize a write or turn a past answer into a reusable approval.

Start with the [documentation guide](docs/README.md), [integration plan](docs/integration-plan.md) and [functional specification](docs/specification.md).
