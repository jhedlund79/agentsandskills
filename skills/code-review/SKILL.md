---
name: code-review
description: Code review guidance for pull requests, feedback, and team standards.
license: Apache-2.0
metadata:
  author: "Jason Hedlund"
  version: "1.0.0"
---

# Code Review Skill

## TL;DR

- Collaborative teaching, not gatekeeping; aim for shared understanding.
- Clarity first: would peer understand without asking?
- Separate concerns: readability, correctness, performance, style.
- Challenge assumptions, not competence; ask why before saying no.
- Tests part of contract; review carefully.
- Complexity smell; simple > clever.
- Performance claims need evidence: benchmarks or profiles.
- Maintainability > microoptimizations.

## Workflow

1. **Context**: Read PR description, understand scope, check test strategy.
2. **Clarity**: Names clear? Structure logical? Comments explain why?
3. **Correctness**: Matches requirements? Edge cases handled?
4. **Performance**: Obvious inefficiencies? Would it scale?
5. **Consistency**: Follows patterns? Uses established abstractions?
6. **Communicate**: Separate must-fix from nice-to-have; be constructive.

## Model Selection

- **Claude**: Complex logic, nuanced security, architectural concerns, performance tradeoffs.
- **GPT-5 mini**: Style consistency, naming clarity, straightforward correctness, test coverage.

## Agent Handoffs

Skill can hand off to:
- **testing-qa**: Test strategy review or improving test coverage.
- **go-style-guide**: Go-specific patterns and conventions.
- **performance-optimization**: Deep performance analysis of flagged code.

## Handoff Protocol

### Envelope Format
Append when handing off to another skill:

```
<handoff>
from: code-review
to: <target>
artifacts: <findings-list | severity-report>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **go-style-guide**: Code changes and patterns applied, for review.
- **testing-qa**: Test code, for review.
- **performance-optimization**: Optimized code, for review.

### Context to Pass
- → **testing-qa**: Must-fix findings lacking test coverage; missed edge cases.
- → **go-style-guide**: Go-specific findings (naming, error handling, interface misuse).
- → **performance-optimization**: Performance findings with file:line locations and profiling targets.

---

## Reference Materials

- SCOPE, TESTS, CLARITY, CORRECTNESS, PERFORMANCE
- MAINTAINABILITY, SECURITY, COMMUNICATION, STANDARDS