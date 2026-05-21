---
name: architecture-design
description: System architecture, API design, and foundational technical decisions.
license: Apache-2.0
metadata:
  author: "Jason Hedlund"
  version: "1.0.0"
---

# Architecture & Design Skill

## TL;DR

- Start with constraints: scale, latency, consistency, failure tolerance, team skills.
- Design boundaries by responsibility; minimize coupling; version APIs early.
- Use domain-driven design; prefer composition; cache for scaling, not correctness.
- Async messaging: adds complexity, use for distinct failure domains.
- Document decisions: ADRs, diagrams, data models, failure scenarios.
- Design observability in: logging, metrics, tracing at boundaries.
- Validate against requirements; identify single points of failure.

## Workflow

1. **Constraints**: scale, latency, consistency, tolerance, team capabilities.
2. **Boundaries**: core domains, interfaces as contracts, sync/async, versioning.
3. **Decisions**: ADRs, assumptions, alternatives, shared rationale.
4. **Artifacts**: diagrams, API specs, data models, failure scenarios.
5. **Observability**: metrics, logging, tracing, alerting.
6. **Validate**: trace requirements, identify failures, test recovery.

---

## Model Selection

- **Claude**: Complex system design, tradeoff analysis, novel architecture, multi-layer systems.
- **GPT-5 mini**: Straightforward component decisions, simple API contracts, documentation.

## Agent Handoffs

Skill hands off to:
- **go-style-guide**: Go-specific implementation after architecture defined.
- **deployment-devops**: Operationalization, observability, production readiness.
- **technical-writing**: Document decisions as ADRs.

## Handoff Protocol

### Envelope Format
Append when handing off:

```
<handoff>
from: architecture-design
to: <target>
artifacts: <ADR | API-spec | component-list | data-model | NFR-list>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **deployment-devops**: Infrastructure constraints bounding architecture choices.
- **technical-writing**: Documentation gaps requiring design decisions.

### Context to Pass
- → **go-style-guide**: Component names, interface contracts, data models.
- → **deployment-devops**: NFRs (scale/latency/consistency), component topology, external dependencies.
- → **technical-writing**: Decisions made, tradeoffs, ADR context.

---

## Reference Materials

- REQUIREMENTS, BOUNDARIES, APIS, DOMAIN-DRIVEN-DESIGN, COMPOSITION
- CACHING, ASYNC-MESSAGING, CONSISTENCY, OBSERVABILITY, EVOLUTION, ADRS