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

- Write for your future self; explain why, not just what.
- Keep docs close to code; outdated docs worse than none.
- READMEs: what, why, how to use, how to contribute.
- ADRs: context, options, chosen approach, tradeoffs.
- Comments explain non-obvious intent; avoid restating code.
- Use examples liberally; show patterns and failures.
- Document contracts: inputs, outputs, side effects, errors.
- Keep docstrings in sync; they're not agent context.
- API docs: overview, examples, patterns, error cases.
- Write simply; clarity > vocabulary.

## Workflow

1. **Audience**: Users or maintainers? What problem? What do they need?
2. **Structure**: Overview, quick-start, examples early, organized by task.
3. **Write**: Explain why first, active voice, short paragraphs.
4. **Examples**: Common patterns, error cases, copy-paste ready.
5. **Contracts**: Document inputs, outputs, side effects, failures.
6. **Maintain**: Keep in sync, link instead of duplicate, remove outdated.

## Model Selection

- **Claude**: Complex system documentation, tradeoff explanations, architecture narratives, runbook scenarios.
- **GPT-5 mini**: API doc templates, code comment generation, example formatting, style consistency.

## Agent Handoffs

This skill can hand off to:
- **architecture-design**: For documenting architecture decisions and system design.
- **deployment-devops**: For operational runbooks and incident response documentation.
- **go-style-guide**: For Go-specific documentation patterns (godoc, examples).

---

## Reference Materials

- READMES, API-DOCUMENTATION, ADRS, CODE-COMMENTS
- GODOC, EXAMPLES, RUNBOOKS, WRITING-STYLE
