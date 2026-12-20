# Bounded pilot contract

**v0.7 proposed profile.** This is the acceptance target for a synthetic diagnosis and a conditional live trial. All live capabilities start unverified. Missing mandatory evidence blocks the relevant path. No approval or deployed adapter is implied.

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

## Source integrity

**K6.** Require evidence from the producer that the original file existed, parsed as an object, passed schema and runtime validation before any defaults or redaction, and corresponds to the returned snapshot revision. Bind ticket, workspace and relevant fields to that observation. Missing version maps to v1 only on that verified object. Reject malformed, synthetic default, missing or unsupported state with FALLBACK. A legitimate empty decision list can support NO_MATCH on the ticket path. An intermediate gap requires valid current state but no fabricated ticket decision. Recheck before use and after sync. Atomic replacement is insufficient for conditional writes. Keep mutations outside Curator. Preserve bounded reconciliation JSON even on nonzero exit, separating confirmed contradiction, unavailable observation and system error. Never treat an exit code alone as proof.

**K7.** Bind the required dataset list to the profile before lookup. For each required worklog or conversation source capture workspace, dataset identity, existing path, schema, readable status and snapshot revision. Require a non-creating read-only open and health evidence tied to the actual query. Reject a changed snapshot or removal after probe. No automatic initialization, broader path, indexing or writable fallback. Preserve the legacy result array and obtain matching health metadata through an authenticated adapter or a negotiated upstream side channel.

| Input | Treatment after policy checks |
|---|---|
| Required source missing, unreadable, wrong root or unknown health | FALLBACK. Do not query an unsafe path or accept a partial array |
| Healthy complete empty query | NO_MATCH only when no other eligible evidence remains |
| Known authorized subset, incomplete conflict coverage | No automatic use. Confirm only an independently supported proposal where permitted |
| Stale or foreign derivative | Exclude it and quarantine ambiguous identity. Never cite foreign data |

## Call budget

I1 uses the [worked envelope](integration-plan.md#goal-example). The following upper bounds illustrate the timeout and successful retry path. Deadline applies to every attempt. The fixture uses no historical lookup for the intermediate choice and requires a current template instead. The full ticket path must budget any required K7 call separately.

| Pool | Planned charges | Ceiling |
|---|---|---|
| Dispatch | Log attempt and retry, Git revision, report preparation and delivery | 5 |
| Lookup | Intake state and service scope, template, policy and grant inspection, pre-use state recheck, post-report sync state and one refresh | 8 |
| Verification | Initial log and revision, initial delivery receipt, final log, revision, receipt and ticket state, plus one reserved delivery reconciliation | 8 |
| Retry and replan | One retry per step and at most one replan across the run | 1 each |

For this fixture the first log and Git operations are agent dispatches. Their independent verifier reads are separate calls. Intake uses two lookups, template one, policy and grant two, ticket recheck one, post-sync one and a bounded refresh one. The registry checks its own pinned revision during finalization. A local comparison of already authenticated bindings consumes no read. Each additional source observation costs one read. The two intake reads carry forward. Reserve four final observations plus one reconciliation slot before optional work. The initial three checks consume the remainder. If no reconciliation is needed its reserved slot stays unused. Local proof evaluation uses no adapter call. Treat the completion notification as a separately authorized host turn outside the goal and issue it as a governed host receipt after completion. Its disposition is linked to the frozen result and cannot schedule further work. If the notification fails, record that failure without claiming it was seen. A required final status delivery would need its own criterion and budget.

Host control traffic has a separate finite binding. Allow one startup probe per required provider, one reserve and finalize per choice, one status lookup per interrupted stage and one authenticated turn acknowledgement per response and one post-completion notice with one sync check. Bound each by the earlier of the configured timeout and remaining deadline. Stop on uncertainty. Count any additional source observation in its primary pool, even during control traffic. No free refresh. If a changed snapshot, split provider or mandatory reconciliation exceeds the remaining allocation, replan within limits or block completion. After expiry use only separately governed safety reconciliation. A post-completion notice can run only under its own active turn authority and time limit.
