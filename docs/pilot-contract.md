# Bounded pilot contract

**v0.7.1 proposed profile.** This is the acceptance target for a synthetic diagnosis and a conditional live trial. All live capabilities start unverified. Missing mandatory evidence blocks the relevant path. No approval or deployed adapter is implied.

## Trust and provider bindings

The foreground Curator supervisor is the host. Select a deterministic fixture adapter first and a **Cursor session bridge** as the first proposed live adapter. Cursor owns real user turns. The supervisor never claims an IDE identity. No unattended startup, CLI-originated conversation or automatic fallback to another client.

| Probe | Accountable owner and location | Required evidence and failure behavior |
|---|---|---|
| K1 | Runtime maintainer, private local CLI and SQLite workspace store | Test authorized root, exclusive lease, access isolation, restart and trace failure. Missing storage permission leaves only disposable simulation |
| K2 | Vault maintainer, Cursor bridge in the bound interactive session | Match actual Cursor process, user, session, workspace, ticket and live mode to an authenticated local endpoint. Reject agent-supplied identity, disconnect or origin mismatch |
| K3 | Operator, separate local control client | OS-authenticated private channel with workspace ACL, session nonce, request ID, revision and expiry. Reject replay and wrong user. Reauthenticate after restart. Only this channel accepts pause, resume, cancel, replies and emergency disable |
| K4 | Registry maintainer, separate local service account and admin endpoint | Operator-only administration. Verify conditional finalize, status lookup, revocation and isolated restore marker. Unknown continuity disables automatic use |
| K5 | Deployment operator, Windows time service and protected recovery journal | Compare synchronized UTC with monotonic elapsed time. Stop sends on drift, rollback or unavailable sync. Keep highest grant revision, fencing epoch and effect ledger position outside restorable workspace data under the recovery service identity. Fail closed on missing or regressed markers |
| K6 | Worklog maintainer, selected local Groovy or Python launcher | Strict source validation, ticket state, service ownership and reconciliation fixtures. Require structured current delivery and closeout observations for any such claim |
| K7 | Memory Ingester maintainer, pinned local launcher and deployed JAR | Non-creating open, dataset health, identity, freshness and coverage tests. Disable unverified retrieval |
| K8 | Agent maintainer, isolated Git reader and disposable test adapter | Match workspace and revision. Reject dirty-base overwrite and shared effects. Disable test execution in the diagnosis trial |
| K9 | Build owner, bounded read-only Jenkins log and metadata adapters | Correlate job, build ID, failing log and revision. Independent Curator diagnosis verifier must reject a mismatched revision or uncertain cause. Metadata alone leaves C1 open |
| K10 | Vault bridge owner, authorized Cursor delivery and independent transcript reader | Match a durable message ID, destination, content revision, timestamp and authenticated delivery status. Runtime report verifier checks citations and required sections. A draft or agent assertion leaves C2 open |
| K11 | Runtime verifier owner, local completion receipt | Recheck current proof graph, owner, goal, scope and limits. Block on any unresolved required dependency |
| K12 | Jira integration owner, proposed authenticated read-only issue adapter | Fetch issue identity, description, required acceptance, status, revision and observation time from the bound Jira instance. Test denied, missing, stale and changed criteria. Block activation or reopen affected proof on drift |
| K13 | Policy owner, proposed local authoritative coverage verifier | Validate a versioned coverage record for the exact workspace, intent, scope and source manifest, including supersession and gaps. Test a hidden contradiction, expired watermark and incomplete subset. No guessing from ranked hits |

For each probe retain provider build, OS identity reference, workspace, observed permissions, bounds, positive and negative fixture results, revisions and expiry in the [capability manifest](capability-catalog.md). Fixture IDs identify required tests. K2, K9 and K10 in particular require interface discovery. If Cursor cannot expose authenticated controls or independent delivery evidence, the live trial stays blocked. K3 control must remain reachable independently of Cursor. A lost control channel suspends dispatch until authenticated recovery. No provider is inferred from a name.

## PLAN and turn policy

Require Vault maintainer review and operator authorization of each row before use. The tighter live constraint always wins. The listed permissions describe a proposed allowlist. Any missing permission blocks that action.

| Boundary | Permitted pilot path | Otherwise |
|---|---|---|
| Before assignment | Operator explicitly establishes PLAN, approves narrow persistence and delivery paths, read set and technical discretion | In RESEARCH observe only permitted facts. Count a requested transition as an interruption |
| Before first write | Separately authorize the supervisor store, journal, registry and recovery paths under applicable Write Gate rules | No persistent trial. R-29 and R-31 confer no runtime permission |
| Routine investigation | Named ticket, repository, template, build and proof reads. Allow deterministic parsing within the approved plan | Ask on uncertainty. Require separate scoped grants for D8 grouping and v3 ordering |
| Unexpected error or plan deviation | R-02 returns immediately to PLAN. Revalidate the approved retry branch before continuing | If approval is required, hold and count the prompt. No silent EXECUTE |
| Visible response | Follow required attribution, sweep, PLAN format and numbered implementation checklist, ticket sync and journaling at Vault-prescribed times | Block delivery if the requested format or timing cannot comply |
| Completion | Recheck the delivered artifact and issue a separate status response after proof | No ticket mutation, deployment or closure. Follow independent controls for future workflows |

One visible assistant response equals one governed turn for this proposed bridge. The report and completion notice are two turns. Internal evaluations are operational events, never extra conversation records. Confirm this interpretation with Vault before enabling K2. Run the required sweep first, use only the existing journal writer once per turn and perform required R-29 synchronization. Re-read state after synchronization before relying on pending decisions or proof. Invalidate changed dependencies. Suppress further sends if the turn cannot be reconciled.

### Turn identity and recovery

The Vault writer owns the response-to-journal mapping and audit reconciliation. The bridge provides the original assignment reference, actual session and a stable, producer-issued response ID per visible reply. Bind the ID to destination, message revision and content digest before submission. Preserve genuine Cursor identity and exact prompt text. Never create a synthetic user prompt or rely on a fresh timestamp for replay.

For one assignment A, report R and notice N must have different response IDs and logical turn keys. A retry of R must retain its original ID and content. Require the producer to prove that the writer and Ingester preserve this distinction end to end. Where a prompt ID identifies the assignment, preserve it as such. Require negotiated response-level identity support before using that path. Never repurpose the same source and prompt pair for both writes under the current deduplication rule.

| State or fault | Required action |
|---|---|
| Prepared | Writer persists response identity, assignment link, payload digest and audit key under authorized storage. Reject changed content under a reused ID |
| Journal committed or acknowledgement lost | Resolve the original response ID to its observation and validate stored content, logical key and source. An existing result or exit zero alone cannot prove a match |
| Audit append interrupted | Under the governed writer lock reconcile the stable key against the durable audit entry. Append only on proven absence. Preserve an existing matching entry. Quarantine ambiguous or conflicting records |
| Complete | Return both observation and audit receipt to the host. A retry returns this disposition without another append. The runtime keeps only sanitized references |

If the current audit format cannot support a keyed lookup, require a versioned writer change with recoverable audit identity before live use. No Curator repair writes. The acceptance trace has two distinct observations and two audit entries even after replay of both responses and faults on each side of the append. A journal receipt does not prove message delivery.

### Governed response sequence

1. Before intake require a Vault-approved policy identifying the actor, recurring operations, private roots, validity, review and revocation boundary for checkpoint, grant, journal and recovery writes. A provisioned directory or a one-time operator approval cannot waive the Write Gate. If live rules would require an EXECUTE transition, block the single-mode fixture.
2. Prove that the bound Cursor bridge can emit R and later N from A without another prompt. Require K3 for a pending operator reply, bound to the exact issue, run, draft or goal revision and session. A chat message alone cannot resume a run. Keep emergency disable reachable when K2 fails.
3. For each visible PLAN response require the active mode on the first line, attributed content, then the numbered implementation checklist as the final analytical section. When R-29 applies, perform and verify required sync and place the accurate `Ticket sync:` footer last. Require Vault approval of this ordering. Record the exact response through the existing writer.
4. Observe the actual Cursor stop hook. A requested follow-up is a separate governed turn if emitted. Count it, suspend the expected two-turn trace and reconcile before proceeding. No silent suppression or unbudgeted send. Distinguish extra responses from operator prompts.
5. Verify independent K10 delivery and the writer disposition for R before completing. Send N only after the terminal receipt under separate bounded authority. Missing ability to emit N blocks pilot entry. Require a distinct K10 readback for N in the trial record. A failed N after completion fails the trial and produces a linked disposition without rewriting C2 or claiming the notice was seen.

## Source integrity

**K6.** Require evidence from the producer that the original file existed, parsed as an object, passed schema and runtime validation before any defaults or redaction, and corresponds to the returned snapshot revision. Bind ticket, workspace and relevant fields to that observation. Missing version maps to v1 only on that verified object. Reject malformed, synthetic default, missing or unsupported state with FALLBACK. A legitimate empty decision list can support NO_MATCH on the ticket path. An intermediate gap requires valid current state but no fabricated ticket decision. Recheck before use and after sync. Atomic replacement is insufficient for conditional writes. Keep mutations outside Curator. Preserve bounded reconciliation JSON even on nonzero exit, separating confirmed contradiction, unavailable observation and system error. Never treat an exit code alone as proof.

**K7.** Bind the required dataset list to the profile before lookup. For each required worklog or conversation source capture workspace, dataset identity, existing path, schema, readable status and snapshot revision. Require a non-creating read-only open and health evidence tied to the actual query. Reject a changed snapshot or removal after probe. No automatic initialization, broader path, indexing or writable fallback. Preserve the legacy result array and obtain matching health metadata through an authenticated adapter or a negotiated upstream side channel.

| Input | Treatment after policy checks |
|---|---|
| Required source missing, unreadable, wrong root or unknown health | FALLBACK. Do not query an unsafe path or accept a partial array |
| Healthy complete empty query | NO_MATCH only when no other eligible evidence remains |
| Known authorized subset, incomplete conflict coverage | MANUAL_REQUIRED with no answer or delegation. Require complete authoritative coverage before any recommendation |
| Stale or foreign derivative | Exclude it and quarantine ambiguous identity. Never cite foreign data |

## Source manifest

Freeze the ordered I1 set at admission. Record each source ID, provider build, workspace, target, authorization, revision, valid-through time and invalidation events. The fixture requires one bounded observation per listed read. Split calls, stale bindings and refreshes are charged separately. Recompute the plan before accepting a provider that needs more calls.

| Stage | Required observations and owner | Failure behavior |
|---|---|---|
| Draft | K6 Worklog state and service scope separately, K12 current Jira issue with acceptance, K8 repository guidance at a named revision | No activation on missing required input. Worklog cannot substitute for Jira. Use pinned synthetic equivalents only offline |
| Choice | K8 current template, K2 effective Vault policy and instruction revision, K4 active grant, K13 coverage for all applicable sources, K6 pre-use state | Validate complete authority and supersession before selection. Unknown mandatory health yields FALLBACK. Known coverage gaps require manual handling |
| Report | K9 job and log bound to build, K8 source revision, K10 independent receipt, K6 post-sync state | Missing receipt triggers reconciliation without resend. Changed scope invalidates affected proof |
| Final | Repeat the eleven observations below with current revisions. K11 validates all dependencies and the live owner before committing | Stop on expired, changed or unavailable required bindings. Invalidate transitively and replan only within the remaining budgets |

K13 must attest complete coverage of the approved source set at a common revision boundary, including current operator instructions and restrictions. It cannot replace mandatory source reads. Require authenticated validity through use or an ordered invalidation channel with a verified current watermark. Any gap, disconnection or intervening change invalidates cached bindings. Re-read only with available capacity. Require the registry to check live policy and revocation at finalization. A later loss of authority blocks pending delivery and invalidates dependent proof without erasing consumed history.

The synthetic assignment explicitly excludes historical decisions from the intermediate ordering choice. The current reviewed template, instructions and scoped rule are sufficient only with approved K13 coverage. Keep the mandatory Vault sweep. If policy or the ticket requires historical evidence, add K7 and its costs before admission or block. No Jira writes, deployments, test runs or ticket closure are included.

## Call budget

I1 uses the [worked envelope](integration-plan.md#goal-example). The following upper bounds illustrate the timeout and successful retry path. Deadline applies to every attempt. The fixture uses no historical lookup for the intermediate choice and requires a current template instead. The full ticket path must budget any required K7 call separately.

| Pool | Planned charges | Ceiling |
|---|---|---|
| Dispatch | Log attempt and retry, Git revision, report preparation and delivery | 5 |
| Lookup | Four draft reads, five choice reads, one post-report state read and one bounded refresh | 11 |
| Verification | Three initial observations, eleven final observations and one reserved delivery reconciliation | 15 |
| Retry and replan | One retry per step and at most one replan across the run | 1 each |

For this fixture the first log and Git operations are agent dispatches. Their independent verifier reads are separate calls. The four draft lookups carry forward, leaving seven at activation. The initial verification reads are the log, Git revision and delivery receipt. Final reads cover log, Git revision, receipt, Worklog state, service scope, Jira issue, repository guidance, template, effective policy, grant status and coverage. The registry checks its own pinned revision during finalization. A local comparison of already authenticated bindings consumes no read. Each additional source observation costs one read. Reserve eleven final observations plus one reconciliation slot before optional work. The initial three checks consume the remainder. Before dispatching the report, additionally protect the still-unspent initial K10 receipt read and the post-sync K6 lookup in their original pools. On the retry path two initial verification reads have been spent, leaving thirteen protected verification reads and at least one protected lookup. After the fifth dispatch perform only these reserved reads, required governed turn handling and local checks. If no reconciliation is needed its reserved slot stays unused. Local proof evaluation uses no adapter call. Treat the completion notification as a separately authorized host turn outside the goal and issue it as a governed host receipt after completion. Its disposition is linked to the frozen result and cannot schedule further work. If the notification fails, record that failure without claiming it was seen. A required final status delivery would need its own criterion and budget.

Host control traffic has a separate finite binding. Allow one startup probe per required provider, one reserve and finalize per choice, one status lookup per interrupted stage and one authenticated writer disposition per response. Separately authorize at most one post-completion notice, one independent K10 notice readback and one sync check under its own finite turn deadline. Bound each by the earlier of the configured timeout and remaining deadline. Stop on uncertainty. Count any additional source observation in its primary pool, even during control traffic. No free refresh. If a changed snapshot, split provider or mandatory reconciliation exceeds the remaining allocation, replan within limits or block completion. After expiry use only separately governed safety reconciliation. A post-completion notice can run only under its own active turn authority and time limit.
