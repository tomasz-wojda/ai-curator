# AI Curator Runtime and state ownership

**v0.7.1 design decision.** The host in the goal and decision contracts is the **AI Curator Runtime**, a proposed local process delivered from this repository. An IDE is a client. AI Vault supplies policy, Worklog supplies ticket operations and Memory Ingester supplies historical evidence. No upstream process is assumed to keep the goal alive.

## Runtime boundary

```mermaid
flowchart TD
    O["Operator CLI"] --> H["Curator Runtime"]
    I["IDE client"] --> H
    V["Vault rules and active session"] --> H
    H --> S[("Run store")]
    H --> R["Read-only resolver and verifier"]
    H --> G["Operator-controlled grant service"]
    H --> W["Worklog reads"]
    H --> M["Memory Ingester reads"]
    H --> A["Agent adapter"]
    A --> E["Authorized tools and external systems"]
    E -->|Observations| H
    O -->|Separate authenticated administration| G
```

| Component | Owner and contract |
|---|---|
| Local supervisor | Curator Runtime starts from an explicit CLI session. One active scheduler per workspace. It watches deadlines, due events, adapter heartbeats and stop requests. It owns the event queue and calls the resolver once per accepted evaluation. |
| Resolver | Pure evaluation of a supplied immutable snapshot. Returns a proposed transition or decision. No clock reads, shell calls or storage writes. The runtime supplies trusted observation time and inputs. |
| Agent adapter | The runtime selects a supported client, binds run, workspace and mode, checks capabilities, dispatches one authorized operation and ingests its result. An agent can propose work but cannot issue a lease, grant, mode change or proof of its own authority. |
| Verifier | Compares current observations to declared checks. The host independently verifies source and target bindings before accepting a proof. |
| Operator interface | Shows intake, pending decisions, progress, evidence, remaining budget, pause, resume, cancellation and emergency disablement. Grant administration is separate from the agent-facing channel. |

Start with the deterministic fixture adapter and the proposed Cursor session bridge. The [pilot contract](pilot-contract.md) assigns K1–K13 locations, caller identities, trust checks and fail-closed behavior. Use the operator control channel separately from Cursor and the grant administrator. Claim support only for capabilities each adapter demonstrates. No in-process MCP server, persistent system service or external queue is required for the first trial.

### Wake and failure behavior

The running supervisor wakes on the earliest due timer or external event. Closing an IDE does not terminate an independently running supervisor. Loss of a required agent marks its outstanding operations uncertain. A disconnected adapter may reconnect only after identity and capability checks. A host crash, machine shutdown or closed foreground CLI stops all scheduling. On explicit restart, recover the last committed checkpoint, reconcile outstanding operations and process overdue events once. No promise of wakeup while the supervisor is down. Count downtime against the absolute deadline.

A write to the runtime store is a host operation. Live use requires an explicit Vault-compatible authorization for this bounded internal persistence. Without it, stay in disposable simulation. Never infer that ticket sync or incident exceptions cover scheduler writes.

## State ownership

| Dimension | Authoritative writer | Conflict handling |
|---|---|---|
| Business objective and required outcomes | Operator approves the normalized goal. Runtime records the revision | Changed business intent requires review. Keep previous versions immutable |
| Jira status and remote actions | Actual target system | Reconcile current remote state before reporting a transition |
| Ticket lifecycle, phase, next_action, decisions and blockers | Worklog through its governed commands | Hold affected steps on disagreement. Never overwrite ticket state to match a plan |
| Goal status, step graph, attempts, timers and next dispatch | Runtime | A proposed next step may differ from Worklog next_action only after checking whether that field imposes a constraint |
| Goal progress and proofs | Runtime verifier | Record verified required criteria separately from Worklog progress. Never synchronize percentages by assignment |
| Ticket locks and sessions | Worklog | Respect incompatible holders even with a valid runtime lease. A Worklog lock does not confer dispatch rights |
| Draft read attempts and costs | Runtime only | Reconcile by attempt ID. Carry spent lookups into activation even after restart |
| Runtime lease and pending effects | Runtime | Fence stale workers. Enforce resource exclusions across active goals in the same workspace |
| Delegation, current policy and live mode | Operator register, Vault policy and trusted session respectively | The most restrictive applicable rule wins |
| Consumption status | Registry service | Serialize finalization with revocation and reconcile by consumption ID |
| Release and actual use | Runtime | Preserve pre-use and release receipts. Never resend an uncertain release |
| Restore continuity | Isolated recovery journal service | Compare highest protected epochs before restart. Quarantine missing continuity |
| Historical evidence | Memory Ingester | Retain only safe references. A historical projection cannot overwrite current facts |
| Response identity and audit reconciliation | Vault writer | Bind each response to the assignment and verified Ingester observation. Resolve interrupted appends by audit key before retry |
| Journal observation | Memory Ingester through the existing Vault writer | Exactly one normal recording path. The runtime receipt is operational evidence, separate from the conversational journal |

The host may propose a compact Worklog update. Only the governed operator workflow can apply it. Never write directly to ticket JSON or mirror a second editable decision list.

## Revision comparison

Capture state, decision, scope, policy, goal, evidence and artifact revisions separately. When no upstream revision exists, compare the full validated relevant snapshot. Include decision body, owner, blocking fields, proposal, repository and service membership, mode and affected dependencies. A schema version identifies format only.

For the first release any changed Worklog snapshot invalidates an outstanding automatic response. If only bookkeeping such as updated_at changed, reread and recompute once under the original budgets. Do not reuse the previous response. Repeated churn yields confirmation or a blocked branch. Permit selective continuation only after parity tests prove an explicit field allowlist safe. A changed artifact or business requirement also triggers [proof invalidation](evidence-model.md#proof-invalidation).

See [execution semantics](execution-semantics.md) for fencing and [operations](operations.md) for deployment, recovery and migration.
