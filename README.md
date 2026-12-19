# AI Curator

AI Curator helps an agent decide when it can answer a recurring ticket question on the operator’s behalf. The proposed initial release supports **automatic resolution, confirmation and manual clarification**. It compares an open Worklog proposal with current ticket evidence and checks what the operator has delegated.

**Documentation only.** No Curator runtime or live delegation policy is installed by this project.

## How a clarification would work

```mermaid
flowchart TD
    A["Agent asks Curator about one ticket decision"] --> B{"Does Vault allow the lookup?"}
    B -->|No| C["Follow the existing Vault workflow"]
    B -->|Yes| D["Check Worklog, Memory Ingester evidence and live scope"]
    D --> E{"Is there one safe, supported proposal?"}
    E -->|No or uncertain| F["Explain any conflict and ask the operator"]
    E -->|Yes| G{"Is automatic use enabled and explicitly delegated for this exact choice?"}
    G -->|Yes| H["AUTO_APPLY — return the answer, grant reference and sources"]
    H --> I{"Does the host still verify the decision, policy and grant?"}
    I -->|Yes| J["Agent uses the selected answer for the next permitted step"]
    I -->|No| F
    G -->|No| K["CONFIRM_REQUIRED — show the proposal and ask"]
    K -->|Confirmed| J
    K -->|Declined| F
    F -->|Operator supplies an answer| J
    F -->|No answer| L["Stop and wait"]
```

**Example.** An operator delegates grouping a particular test summary by service. If the current Worklog proposal matches, fresh evidence supports it and Vault permits automatic use, the agent groups the summary by service without asking again. With no valid grant, the agent asks for confirmation. Conflicting evidence calls for an open question. Failed checks return to normal clarification.

The initial release includes the automatic branch. Live use defaults to confirmation until the operator opts in and the [policy and replay checks](docs/implementation-plan.md#phase-4--pilot-with-vault) pass. Choosing a format cannot authorize a write, resolve a ticket or expand an approved plan.

## How it fits

| Project | Responsibility |
|---|---|
| ai-vault | Agent behavior, modes, Write Gate, memory synchronization and turn recording policy |
| ai-worklog-framework | Live ticket state, decision commands and operator tooling |
| ai-memory-ingester | Ingestion, indexing, retrieval, ranking and freshness signals |
| ai-curator | Scope, conflict and delegation checks, answer selection and traceable outcomes |

Start with the [documentation guide](docs/README.md), [architecture](docs/architecture.md), [resolution rules](docs/specification.md#resolution-order) and [implementation plan](docs/implementation-plan.md).
