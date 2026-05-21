---
name: technical-writing
description: Technical documentation, code comments, ADRs, and developer communication.
license: Apache-2.0
metadata:
  author: "Jason Hedlund"
  version: "1.0.0"
---

# Technical Writing Skill

## TL;DR

- Write for future self; explain why, not what.
- Keep docs close to code; outdated docs worse than none.
- READMEs: what, why, how to use, how to contribute.
- ADRs: context, options, chosen approach, tradeoffs.
- Comments explain non-obvious intent; avoid restating code.
- Use examples liberally; show patterns and failures.
- Document contracts: inputs, outputs, side effects, errors.
- Keep docstrings in sync; not agent context.
- API docs: overview, examples, patterns, error cases.
- Write simple; clarity > vocabulary.

## Workflow

1. **Audience**: Users or maintainers? What problem? What they need?
2. **Structure**: Overview, quick-start, examples early, organized by task.
3. **Write**: Explain why first, active voice, short paragraphs.
4. **Examples**: Common patterns, error cases, copy-paste ready.
5. **Contracts**: Document inputs, outputs, side effects, failures.
6. **Maintain**: Keep in sync, link not duplicate, remove outdated.

## Model Selection

- **Claude**: Complex system docs, tradeoff explanations, architecture narratives, runbook scenarios.
- **GPT-5 mini**: API doc templates, code comment generation, example formatting, style consistency.

## Agent Handoffs

Skill hands off to:
- **architecture-design**: For documenting architecture decisions and system design.
- **deployment-devops**: For operational runbooks and incident response docs.
- **go-style-guide**: For Go-specific doc patterns (godoc, examples).

## Handoff Protocol

### Envelope Format
Append when handing off to another skill:

```
<handoff>
from: technical-writing
to: <target>
artifacts: <ADR | README | runbook | API-doc | godoc>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **architecture-design**: Decisions made, tradeoffs, ADR context to capture.
- **deployment-devops**: Runbook requirements, SLA decisions, on-call procedures.

### Context to Pass
- → **architecture-design**: Doc gaps exposing missing design decisions.
- → **deployment-devops**: Operational procedure requirements surfaced while writing runbooks.

---

## Reference Materials

- READMES, API-DOCUMENTATION, ADRS, CODE-COMMENTS
- GODOC, EXAMPLES, RUNBOOKS, WRITING-STYLE