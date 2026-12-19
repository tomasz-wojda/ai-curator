# AI Curator

AI Curator is a harness-independent decision intelligence layer for answering recurring agent clarification questions using approved operator decisions and evidence retrieved through Jester.

**Principle:** Jester remembers; AI Curator decides; the existing worklog framework authorizes and executes.

## Scope
- Cursor-first MCP integration, reusable by other agents.
- Three decision modes: `auto`, `confirm`, `manual`.
- Approval of an answer for a single task is separate from approval as reusable knowledge.
- Conservative abstention on conflicts, stale context, missing evidence, or policy restrictions.

## Documentation
- [Design](design.md): concepts, lifecycle, innovations, and roadmap.
- [Specification](specification.md): functional requirements and acceptance criteria.
- [Architecture](architecture.md): components, Mermaid diagrams, and Jester contract.
- [Agent guidance](AGENTS.md): engineering and safety rules.

## Roadmap
1. Manually approved decisions and Jester adapter.
2. Cursor MCP resolver and approval gate.
3. Historical extraction and human-reviewed promotion.
4. Fingerprinting, decision graph, drift detection, proactive clarification prevention.
5. Historical replay, calibration, and carefully scoped autonomy.

## Status
Design baseline only. No runtime, integration, or working approval interface is implemented. Jester's actual API must be inspected before implementation.
