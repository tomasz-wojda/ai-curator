# Capability catalog and context acquisition

**v0.7.1 · proposed discovery contract.** Source support does not imply a deployed or authorized capability. The runtime binds names to registered adapters outside conversational input. A missing capability blocks only work that depends on it.

## Capability record

Record ID and version, provider and build, supported runtime and platform, typed inputs and outputs, permitted modes, target scope, read or effect class, required authorization, timeout, output bound, cost pool, retry and reconciliation behavior, redaction, evidence type and last successful probe. A verifier also declares the target revision it can independently observe. Reject unknown capabilities and caller-provided shell text.

Probe identity and read-only compatibility at startup and after runtime changes. Never exercise an effect just to discover whether it exists. Distinguish available, unavailable, unauthorized, degraded and unverified. Only a verified provider with effective permission can dispatch. Expired probes require a safe refresh.

| Proposed capability | Provider and current evidence | Minimum probe or safe alternative |
|---|---|---|
| jira-issue-read | K12 proposed read-only Jira adapter | Bind current description, acceptance and status to an issue revision. Reject stale or inaccessible requirements |
| authority-coverage-read | K13 proposed coverage verifier | Require manifest completeness, current revisions and supersession coverage before recommendation |
| guidance-read, template-read | K8 scoped repository reader | Read applicable guidance and report template separately. Pin identities and revisions |
| ticket-state-read | Worklog state show in Python and Groovy | Compare v1 and v2 synthetic state and redaction. Absent tickets remain unknown |
| service-owner-read | Worklog catalog and repository metadata | Match stable service and repository identifiers. Escalate unresolved disagreement |
| ticket-history-read | Memory Ingester ticket CLI | Prove canonical ticket, workspace, freshness and origin. Otherwise treat rows as leads only |
| external-reconcile | Worklog reconcile status with JSON | Distinguish success, blocking contradictions, unavailable observations and errors. A matching summary alone cannot identify an effect |
| delivery-read, closeout-read | Inspected Groovy reports are human-readable | Use verified structured source observations. Require an additive JSON contract if fields cannot be obtained safely |
| build-metadata-read | Worklog Jenkins operator, Groovy-specific service tooling | Verify actual job, build ID and result. Do not equate metadata with logs |
| build-log-read | No verified live interface in the inspected example | Supply a redacted synthetic log adapter first. Require an authorized provider with bounded output before the live diagnosis trial |
| repository-revision-read | Proposed agent Git adapter | Verify workspace and matching revision, preserve unrelated changes |
| test-run | Proposed isolated agent adapter | Establish permitted target, effect class, test command identity, exit status, revision and report location |
| build-diagnosis | Proposed independent verifier | Correlate failure mechanism, log identity and source revision against a labelled case. Uncertain cause remains open |
| report-review | Proposed host verifier | Verify required sections, citations, revision and observed delivery receipt. A draft or agent assertion is insufficient |
| goal-receipt | Proposed runtime | Recheck all required proofs, owner and current goal revision. Record actual external state separately |

Do not silently substitute Groovy for Python, an unregistered shell command for a missing provider or an IDE for a disconnected worker. A capability name in an example is a fixture until its probe passes.

## Context acquisition

Classify the missing input before choosing a lookup. Start with the narrowest authoritative available source. Record question, target, attempted sources and revisions, safe result references, failure class and remaining budget. Reuse an observation only while its scope, authority and freshness remain valid.

| Missing input | First source | Next permitted check | Stop condition |
|---|---|---|---|
| Ownership | Current catalog | Repository metadata and ticket scope | One verified mapping or an unresolved conflict |
| Technical convention | Applicable repository instructions and existing code | Matching tests and accepted implementation patterns | One permitted option within the approved plan, otherwise ask |
| Business intent | Current operator instruction and Jira acceptance | Worklog and explicit clarifications | Clear required outcome or a question for the operator |
| Workflow preference | Approved guidance view | Current workflow template and scoped rule | Supported proposal, or confirmation or manual handling |
| Root cause | Current logs and diagnostics | Matching code, configuration and reproducible test | Mechanism verified or missing proof identified |
| Deployment state | Authorized live target | Delivery record and reconciliation | Target revision independently confirmed or unresolved |
| Policy or authority | Vault rules, session and authority service | Current approval receipt | Verified permission or hold. Historical similarity cannot resolve this |

Track distinct source, query and revision combinations. Do not repeat an unchanged lookup after failure without new facts or a scheduled retry. Stop on sufficient evidence, denied scope, unresolvable contradiction, exhausted lookup allowance or deadline. Hold the branch and pursue independent ready work before a consolidated escalation. Never widen into another ticket’s private history to satisfy a reusable rule.

## Pilot bindings

Use the [K1–K13 provider matrix](pilot-contract.md#trust-and-provider-bindings) as the fixture manifest index. K6 covers ticket, service, reconciliation, delivery and closeout reads. K7 covers history. K8 covers Git and tests. K9 covers build metadata, log and diagnosis. K10 covers report delivery, receipt and review. K11 owns goal verification. K12 and K13 bind Jira acceptance and coverage to the [source manifest](pilot-contract.md#source-manifest). K1–K5 bind the supervisor, session, control, registry and recovery services. Require the exact probe under the active profile before relying on any provider.
