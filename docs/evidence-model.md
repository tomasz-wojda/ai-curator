# Evidence identity, freshness and completion

**v0.7.1 · proposed validity rules.** A search result is a lead. A proof must establish the required fact at the correct revision, with traceable origin and sufficient authority.

## Evidence contract

| Fields | Validation |
|---|---|
| evidence_id, source_id, source_revision, origin_event_id | Stable references to this observation and its underlying source. Row numbers and result rank are insufficient |
| workspace_id, canonical_ticket_key, source association | Verify exact workspace and canonical key from trusted metadata for ticket evidence. A ticket mention alone is insufficient. Shared repository evidence binds to the approved repository and target independently |
| derived_from, independence_group | Parent references and original observation group. Missing lineage cannot prove independence |
| observed_at, available_at, retrieved_at | UTC time of observation, first trustworthy availability and current read. Exclude future or uncertain facts from time-correct replay |
| authority_type, freshness, authoritative_through, newer_evidence_through | Separate authority from freshness. Unknown or stale support cannot justify automatic use |
| target_id, target_revision, locator, integrity status | Verify the actual artifact, revision and safe locator before use. Reject unresolved, modified or inaccessible references |
| sensitivity, access scope, retention class | Apply current access checks again on display and resume. Store safe references instead of secrets or raw transcripts |

A turn, a worklog paraphrase, a capsule, a resume digest and a prior Curator receipt derived from one statement count as one observation. Follow parent links to roots. Group shared roots together. Missing parents, cycles or competing identities make the evidence insufficient for automatic corroboration. A grant authorizes a choice but cannot corroborate itself. Require independent current support such as a matching template or repository convention. For a live fact, a single authoritative independent verifier may suffice if the criterion says so.

## Mandatory retrieval safeguards

1. **Canonical identity.** AB1-23 and AB-123 both become ab123 under the inspected facet function. Verify canonical identity before materialization, after candidate expansion and before returning a citation. Quarantine ambiguous or overwritten sources and rederive from originals. Never assign the query key to a candidate as proof.
2. **Freshness.** Treat a stale capsule as disqualifying for affected supporting chunks even if a chunk says fresh. The inspected ingester emits an authoritative candidate pool but the propagation check uses authority. Require a regression with a stale capsule, initially fresh authoritative chunk and newer contradiction. Until proved, exclude affected chunks from automatic use.
3. **Coverage.** A top-20 result cannot rule out a contrary instruction at rank 21. Check current instructions, live state, supersession, grant validity and authoritative contradiction coverage independently. Require a source-specific coverage watermark or a complete authoritative lookup for the relevant scope. If neither exists, withhold every recommendation, including confirmation. No evidence of conflict is not proof of agreement.
4. **Precedence.** Apply the [decision contract](specification.md#resolution-order). A known applicable contradiction outranks staleness. Ambiguous coverage with no known contradiction requires manual handling. A failed mandatory lookup yields fallback. Keep unrelated branches available.

## Proof invalidation

A proof contains proof ID, goal ID and revision, criterion ID, target and revision, verifier ID and version, observation time, result, evidence references, dependency revisions and freshness deadline. The host resolves every reference and verifies current scope. Consider proof expired at the deadline. Reject self-reported success without a trustworthy observation.

Maintain directed edges from each input, artifact, criterion and proof to its dependants. On a changed input, mark the directly affected nodes invalid, traverse every dependent edge once and reopen affected criteria. Discard pending dependent dispatches and stop affected automatic consumption. Reject cycles at intake. If change impact is unknown, invalidate the whole affected goal conservatively.

Example: implementation revision A is replaced by B. Unit tests, integration tests, deployment and deployment verification bound to A become invalid. An independent ownership check can survive if its source and target are unchanged. After a business goal revision, revalidate retained proof against the new criteria and create an explicit new binding. Never relabel an old observation without verification.

## Completion receipt

Before GOAL_VERIFIED, use reserved verification reads to recheck the active goal, target revisions, unresolved operations and required proofs. Record the final observation time, each required criterion and result, optional omissions, actual board and delivery status, unresolved nonblocking limitations and receipt ID. Missing final capacity, a changed target, expired evidence or an uncertain required effect prevents completion. A false positive discovered later creates a linked correction and requires a newly authorized run for further action.

## Delivery and final verification

For the [diagnosis pilot](pilot-contract.md#call-budget), C1 depends on current log and source revision. C2 depends on C1, current formatting authority, reviewed content and independently observed K10 delivery. Record the message ID, destination, content revision, delivery time, verifier and source revision. A missing acknowledgement holds C2 for reconciliation without resend. A changed build invalidates C1 and C2 transitively. A later correction uses a linked receipt after completion.

For I1 bind every [required source](pilot-contract.md#source-manifest) to proof. A change to Jira acceptance requires goal review. Template, coverage, policy or grant drift reopens dependent C2 proof. Consumed authority remains historical. K10 readback and reconciled report journal evidence are separate prerequisites. The original prompt, a generated response or a journal success code cannot prove delivery. Reserve eleven final checks and one delivery reconciliation before optional work. A lost delivery acknowledgement permits one correlated reconciliation, never a speculative second report.

Reserve by required observation, including mandatory reconciliation. A criterion count cannot estimate provider calls. If the channel only exposes a draft, block C2. Changing the goal to preparation requires a new approved revision. The separate completion notice cannot serve as its own proof.
