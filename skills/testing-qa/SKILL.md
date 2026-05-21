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
- Coverage signal; test edge cases and error paths.
- Unit: fast, isolated, deterministic. Integration: verify contracts.
- Table-driven tests; clear names explain scenario.
- Test what you don't control; defensive testing matters.
- Fuzz finds missed edges; property-based for complex logic.
- Flaky worse than none; understand timing and dependencies.
- Performance testing continuous; benchmark hot paths before/after.

## Workflow

1. **Identify**: happy paths, edge cases, errors, misuse, external failures.
2. **Choose**: unit (fast, isolated), integration (contracts), e2e (sparingly), performance.
3. **Design**: table-driven tests, clear names, arrange-act-assert.
4. **Test edges**: boundaries, concurrency, invalid input, timeouts, cleanup.
5. **Measure**: focus critical paths and behavior, not lines.
6. **Advanced**: property-based, fuzz, benchmarks.

## Model Selection

- **Claude**: Complex test strategies, edge case discovery, property-based design, flaky test diagnosis.
- **GPT-5 mini**: Table-driven templates, coverage calculations, straightforward test fixes.

## Agent Handoffs

Skill hands off to:
- **code-review**: Review generated test code or fix test issues.
- **performance-optimization**: Design and implement performance tests.
- **go-style-guide**: Go-specific testing patterns and benchmarks.

## Handoff Protocol

### Envelope Format
Append when handing off:

```
<handoff>
from: testing-qa
to: <target>
artifacts: <test-suite | benchmark-suite | coverage-report | edge-cases>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **go-style-guide**: Test strategy, table-driven targets, edge cases, fuzz candidates.
- **performance-optimization**: Benchmarks for test suite; regression thresholds.
- **code-review**: Must-fix findings lacking test coverage.

### Context to Pass
- → **code-review**: Test code produced; patterns used.
- → **performance-optimization**: Benchmark suite structure; hot paths to profile.
- → **go-style-guide**: Go testing patterns needed (testify, httptest, goleak, etc.).

---

## Reference Materials

- UNIT-TESTING, TEST-DESIGN, COVERAGE, INTEGRATION-TESTING
- ERROR-TESTING, EDGE-CASES, MOCKING, FLAKINESS, PERFORMANCE-TESTING, ADVANCED-TESTING