---
name: testing-qa
description: Test design, QA strategy, and quality assurance practices.
license: Apache-2.0
metadata:
  author: "Jason Hedlund"
  version: "1.0.0"
---

# Testing & QA Skill

## TL;DR

- Test behavior, not implementation; catch real bugs.
- Coverage is a signal; test edge cases and error paths.
- Unit tests: fast, isolated, deterministic. Integration: verify contracts.
- Use table-driven tests; clear names explain the scenario.
- Test what you don't control; defensive testing matters.
- Fuzz testing finds missed edge cases; property-based for complex logic.
- Flaky tests worse than no tests; understand timing and dependencies.
- Performance testing continuous; benchmark hot paths before/after.

## Workflow

1. **Identify**: happy paths, edge cases, errors, misuse, external failures.
2. **Choose**: unit (fast, isolated), integration (contracts), e2e (sparingly), performance.
3. **Design**: table-driven tests, clear names, arrange-act-assert.
4. **Test edges**: boundaries, concurrency, invalid input, timeouts, cleanup.
5. **Measure**: focus on critical paths and behavior, not lines.
6. **Advanced**: property-based, fuzz testing, benchmarks.

## Model Selection

- **Claude**: Complex test strategies, edge case discovery, property-based test design, flaky test diagnosis.
- **GPT-5 mini**: Table-driven test templates, coverage calculations, straightforward test fixes.

## Agent Handoffs

This skill can hand off to:
- **code-review**: For reviewing generated test code or fixing test-related issues.
- **performance-optimization**: For designing and implementing performance tests.
- **go-style-guide**: For Go-specific testing patterns and benchmarks.

---

## Reference Materials

- UNIT-TESTING, TEST-DESIGN, COVERAGE, INTEGRATION-TESTING
- ERROR-TESTING, EDGE-CASES, MOCKING, FLAKINESS, PERFORMANCE-TESTING, ADVANCED-TESTING
