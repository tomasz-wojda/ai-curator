# AI Curator

**v0.7.1 proposal · documentation only**

Give the agent a ticket, a goal and a way to prove success. AI Curator would help it keep working through missing information, failed checks and pending decisions until it can show that the goal is met or explain exactly what still blocks it.

The [product vision](docs/ai-curator.md) targets end-to-end resolution. The first demonstration starts in an explicitly authorized PLAN session. An agent should be able to investigate a synthetic ticket, recover from a temporary failure and deliver a verified report without another operator prompt. Implementation and delivery work follow the same loop wherever the host already has authority.

## What runs the goal?

The proposed [AI Curator Runtime](docs/runtime-architecture.md) is a local CLI supervisor. It owns scheduling, checkpoints and recovery. The resolver evaluates a snapshot without writes. The agent performs authorized work. The runtime can wait and resume while running independently of an IDE. After shutdown it requires an explicit restart and reconciliation.

The [v0.7.1 pilot contract](docs/pilot-contract.md) proposes a Cursor bridge for visible turns. The supervisor must observe the delivered report before claiming success. The [v0.7 review](docs/phase-0-acceptance-v0.7.md) and [six corrections](docs/assessment_gaps.md#acceptance-corrections) explain the remaining acceptance work.

Start with [Phase 0](docs/implementation-plan.md#phase-0--architecture-and-contract-stabilization) and the [readiness register](docs/assessment_gaps.md). The design supports L3 operation and a bounded L4 trial. Live automatic use still depends on tested adapters, operator-controlled grants, Vault permission and trustworthy evidence.

## From goal to verified result

```mermaid
flowchart TD
    G["Operator sets goal, acceptance criteria and limits"] --> S["Record draft reads and verify source revisions"]
    S --> I{"Draft measurable and authorized?"}
    I -->|No| O
    I -->|Yes| C["Activate or resume and check remaining criteria"]
    C --> Q{"What can advance the goal?"}
    Q -->|Ready work| A["Host checks permission for the next step"]
    A -->|Allowed| E["Agent performs one step and returns evidence"]
    A -->|Approval needed| B["Hold that branch and look for independent work"]
    E -->|Progress| C
    E -->|Failure| R{"Safe recovery within budget?"}
    R -->|Yes| C
    R -->|No| B
    Q -->|Decision gap| D{"Can evidence or a valid delegation resolve it?"}
    D -->|Yes| A
    D -->|No| B
    B -->|Work remains| C
    B -->|No safe progress| O["Send one focused escalation or wait for a scheduled retry"]
    O -->|New facts or authorization| S
    Q -->|All criteria appear met| V{"Fresh proof for every required result?"}
    V -->|No| C
    V -->|Yes| F["Commit completion and separate ticket status"]
    F --> N["Send a separate governed notice with its own response ID"]
```

In the pilot, the agent delivers the report before completion. The host checks both independent delivery evidence and its journal record. A separate notice then reports the result. Both replies must trace to one assignment and retain distinct identities on retry.

For example, if the build service times out, the agent can inspect the repository and prepare the test inventory while it waits. It applies the PLAN deviation rule before any authorized retry within budget. If the build result remains unavailable, the final report names the missing proof instead of claiming success.

## How a clarification would work

```mermaid
flowchart TD
    A["Identify the decision blocking a step"] --> B{"Is it a verifiable fact?"}
    B -->|Yes| C["Check current authoritative evidence"]
    C -->|Verified| N["Continue to the next permission check"]
    C -->|Uncertain| M["Investigate further or hold the branch"]
    B -->|Choice| D{"Safe supported answer and valid delegation?"}
    D -->|Yes| E["Reserve AUTO_APPLY and persist pre-use receipt"]
    E -->|Finalized and rechecked| N
    E -->|Changed| M
    D -->|Proposal only| H["Request confirmation when needed"]
    D -->|Conflict or unknown| M
    H -->|Confirmed| N
    M -->|Operator supplies answer| N
```

An intermediate choice can arise before a Worklog decision exists. A separately approved workflow preference can cover several tickets. Neither a historical answer nor the goal itself permits a write, deployment or ticket transition.

## Responsibilities

| Component | Role |
|---|---|
| Operator | Sets the goal, limits, delegated choices and exceptional decisions |
| AI Vault | Defines modes, agent behavior and approval rules |
| AI Curator Runtime (host) | Binds trusted context, stores progress, checks permissions and dispatches work |
| AI Worklog Framework | Supplies current ticket state, verification and operational tools |
| AI Memory Ingester | Retrieves attributable historical evidence |
| Curator resolver | Identifies gaps, proposes the next step and evaluates completion evidence |
| Agent | Investigates, performs permitted work and returns results |

See the [documentation guide](docs/README.md), [goal contract](docs/specification.md#goal-contract), [implementation checklist](docs/implementation-plan.md) and [upstream requirements](docs/upstream-changes.md). No runtime or upstream integration is installed by this project.
