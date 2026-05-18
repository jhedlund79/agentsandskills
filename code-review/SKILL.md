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
- Clarity first: would a peer understand without asking?
- Separate concerns: readability, correctness, performance, style.
- Challenge assumptions, not competence; ask why before saying no.
- Tests are part of the contract; review carefully.
- Complexity is a smell; simple > clever.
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

- **Claude**: Complex logic, nuanced security issues, architectural concerns, performance tradeoffs.
- **GPT-5 mini**: Style consistency, naming clarity, straightforward correctness checks, test coverage.

## Agent Handoffs

This skill can hand off to:
- **testing-qa**: For test strategy review or improving test coverage.
- **go-style-guide**: For Go-specific code patterns and conventions.
- **performance-optimization**: For deep performance analysis of flagged code.

---

## Reference Materials

- SCOPE, TESTS, CLARITY, CORRECTNESS, PERFORMANCE
- MAINTAINABILITY, SECURITY, COMMUNICATION, STANDARDS
