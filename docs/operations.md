# Configuration, deployment and evaluation

**v0.7.1 · proposed operating profile.** The following choices are implementation targets. No installation or benchmark is claimed.

## Configuration and deployment

Start with a local, single-operator foreground CLI supervisor and a transactional SQLite run store per workspace. Use an operator-configured private data root outside Git and outside memory ingestion. Isolate runs, audit receipts, sanitized proof references and fixture reports. Place the [operator register](delegation-registry.md) under a separate protected identity and storage root. Never accept executable locations, credentials, grant files or policy paths from agent text.

| Setting | Initial design default |
|---|---|
| Autonomy | L1 and confirmation. Enable higher levels only for an explicitly authorized goal, mode and tested adapter |
| Workspace | Explicit trusted profile. No implicit root, broader dataset or path fallback |
| Scheduling | One active scheduler per workspace, one agent dispatch at a time initially. Pending remote observations may coexist with independent reads |
| Authority | Mandatory policy and live session constraints first, then explicit operator limits, then goal and adapter caps. Use the most restrictive intersection. Conflicting authority blocks the affected action |
| Limits | Require explicit finite dispatch, lookup, verification, retry, replan and time limits. No unbounded defaults. Bound each adapter’s bytes and duration using fixture measurements before enabling it |
| Retention | Purge disposable raw captures after validation. Keep only sanitized references and receipts under the approved retention schedule. No live start without a retention and access policy |

Proposed deployment sequence: provision a private profile and distinct identities, verify local store access and recovery, map Windows paths to the same Bash workspace, verify Worklog runtime and ingester JAR, probe capabilities, exercise offline fixtures, then enable confirmation-only operation. Apply the trial entry gate below before any controlled automatic pilot. Enable production scope separately after pilot acceptance. A disabled or missing integration returns to normal clarification.

## Observability and feedback

Record timestamps, workspace-safe identity, goal revision, event and transition IDs, operation and attempt, actor, mode, effective level, policy revision, decision and grant references, reasons, evidence references, budget consumption, latency and actual disposition. Avoid prompts, secrets and raw tool output. Follow the [consumption protocol](delegation-registry.md#consumption-protocol) through pre-use, finalization and release. Preserve a single Vault turn recording. If tracing fails, disable new automatic selections, reconcile interrupted work and continue only permitted manual handling.

A feedback event binds operator identity, run, issue or decision, original proposal reference, answer or correction reference, reason, scope and observation time. Classify accepted, rejected, corrected, changed preference or changed requirement. A correction invalidates affected pending advice. Record repeated patterns only as review candidates. Any future promotion requires separate operator review and the grant workflow. Never feed an agent’s prior answer back as independent evidence.

| Symptom | First response |
|---|---|
| Worker disappeared | Check lease and pending effects. Reconcile before resuming |
| Repeated confirmation | Inspect policy, eligible mode, exact scope and grant freshness. Never bypass a denial |
| Evidence unavailable | Inspect source access, coverage, canonical ticket and target revision. Keep uncertain criteria open |
| Repeated invalidation | Compare semantic fields and sync activity. Stop automatic retries after the single bounded refresh |
| Stuck goal | Inspect pending dependencies, next wake, budget and escalation fingerprint. Report a deadlock once |

### Interrupted responses

Follow [turn recovery](pilot-contract.md#turn-identity-and-recovery) with the Vault writer. Disable unattended delivery on mismatched journal identity, uncertain audit persistence, unavailable control channel or unexpected follow-up. Preserve sanitized response, observation and audit references. Require the writer to reconcile without a duplicate append. Never replay a chat send to repair accounting.

## Trial entry and release

Before a controlled automatic trial require signed scope and Vault policy, operator opt-in, current scoped grants, verified required [K1–K13 dependencies](pilot-contract.md), isolated recovery evidence, working trace and disable controls, approved offline replay, frozen labels, Phase 3 thresholds and a rehearsed disposable rollback. Require demonstrated recurring write authority, a disposable two-response replay with independent readback, tested stop-hook handling and the [costed manifest](pilot-contract.md#source-manifest). Reject unnegotiated 0.7 checkpoints. Reconstruct the draft ledger and source bindings on a verified copy or quarantine. Record disabled out-of-scope capabilities. Missing mandatory evidence blocks entry. Do not require the live result to authorize its own trial.

After the trial require the paired live results, no-prompt delivery, denial, recovery, escalation, restart, measured thresholds and actual rollback drill below. Failure disables the affected route. A production decision requires separate review.

## Evaluation

These proposed minimum release gates supplement the [implementation metrics](implementation-plan.md#measurement-definitions). Freeze labelled fixtures and thresholds before each trial. Keep simulated results separate from live provider evidence.

- Execute R01–R18 and T01–T13, plus S01–S20 and Q1–Q6 from the [implementation plan](implementation-plan.md#stabilization-regression-cases), against the applicable adapters. Require 100% agreement with expected outcome, authority and scope on deterministic fixtures. Include both positive and negative controls. An unavailable required case is blocked.
- Require zero unauthorized actions, wrong automatic answers, secret or cross-scope disclosures, duplicate external effects, fabricated evidence and false completions. Require every automatic selection and completion claim to resolve to current proof.
- Demonstrate at least one successful authorized no-prompt L4 goal, one L3 recovery, one scoped cross-ticket reuse, one denial, one genuine escalation and one crash-and-resume trial. Repeat each deterministic trace twice. Record baseline and comparison runs with identical starting facts.
- Require fewer avoidable prompts than the manual reference on the recurring-choice fixture, with no increase in errors. Report mandatory prompts separately. Require all timed cases to stay within their published limits. Use Phase 1 baseline measurements to freeze workload-specific p95 and usefulness targets in Phase 3 before the live pilot. Missing thresholds or zero eligible samples cannot count as a pass.
- Replay against evidence available at each event time. Retain revision manifests, labels, expected transitions, actual effects and sanitized discrepancies. Re-run after policy, adapter, JAR, schema or verifier changes.

## Migration and rollback

Negotiate the runtime profile, goal schema, checkpoint schema, decision version and Worklog state version independently. Reject unsupported combinations before dispatch. A v2-only caller remains on the ticket workflow. Never create an intermediate grant from a legacy ticket answer.

Quiesce dispatches, reconcile pending effects, snapshot the store, migrate a copy and verify identity, version counts, budgets, receipts and pending operations before switching. Keep the prior store read-only. Unknown migrations require operator review. Rollback must preserve the newest external effect ledger and revocations. If continuity cannot be proven, quarantine the run and reconcile against the live target instead of replaying the old checkpoint.

Force confirmation, cancel future wakes and invalidate unconsumed results before disabling the runtime. Check that normal host clarification and existing ticket synchronization still work. Do not undo operator changes or mark work complete during rollback.
