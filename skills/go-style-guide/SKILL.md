---
name: go-style-guide
description: Go (Golang) engineering guidance for packages, services, CLIs, API design, error handling, logging, config, testing, benchmarks.
license: Apache-2.0
metadata:
  author: "Benjamin Cane"
  version: "1.0.1"
---

# Go (Golang) Style Guide Skill

## TL;DR

- Design for testability first; inject dependencies, keep logic pure.
- `Config` in → concrete struct out; validate, default, document knobs.
- Errors are contracts: sentinels for branching; wrap with `%w` or `errors.Join`.
- Packages reusable by default: no globals, no default logging, no surprise side effects.
- Coverage is signal; test edge cases and misuse paths, not happy paths only.
- Accept interfaces, return structs; consumers usually define interfaces.
- Keep `main.go` thin; follow existing repo conventions.
- Benchmark hot paths; run `-race` for concurrency code.
- Contracts (signatures, config, errors, docs) as important as code.

## Workflow

1. **Inspect repository**: Read existing layout, constructors, tests, errors.
2. **Define contract**: Package boundary, config shape, return type, sentinel errors, shutdown.
3. **Test early**: Table-driven units, fuzz tests for input-heavy code, benchmarks for hot paths.
4. **Implement**: Smallest change, follow layout, thin `main.go`, avoid new abstractions.
5. **Verify**: Run `gofmt`/`goimports`, `go test`, `go test -race`, benchmarks if claiming performance.
6. **Check contract**: Docs, comments, config defaults, error behavior match code.

## Model Selection

- **Claude**: Complex API design, error contract decisions, concurrency patterns, package architecture.
- **GPT-5 mini**: Constructor templates, interface formatting, test scaffolding, config validation.

## Agent Handoffs

Skill hands off to:
- **code-review**: Review Go code changes and PRs.
- **testing-qa**: Go testing strategy and benchmarking.
- **architecture-design**: Go service and package design.
- **performance-optimization**: Go performance profiling and optimization.

## Handoff Protocol

### Envelope Format
Append when handing off:

```
<handoff>
from: go-style-guide
to: <target>
artifacts: <package-contract | interface-def | error-types | config-shape | test-strategy>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **architecture-design**: Component names, interface contracts, data models to implement.
- **deployment-devops**: Graceful shutdown requirements, health check endpoints needed.

### Context to Pass
- → **code-review**: Code changes produced, patterns applied, deviations from standard.
- → **testing-qa**: Test strategy, table-driven targets, edge cases, fuzz candidates.
- → **performance-optimization**: Hot paths, allocation-heavy areas, concurrency concerns.
- → **architecture-design**: Package design decisions constraining system boundaries.

---

## Reference Materials

- CONFIG, INTERFACES, ERRORS, LOGGING, DOCUMENTATION
- LAYOUT, BENCHMARKS, TESTING, CONCURRENCY, REVIEW-CHECKLIST