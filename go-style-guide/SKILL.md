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
- `Config` in → concrete struct out; validate, default, and document knobs.
- Errors are contracts: use sentinels for branching; wrap with `%w` or `errors.Join`.
- Packages reusable by default: no globals, no default logging, no surprise side effects.
- Coverage is a signal; test edge cases and misuse paths, not just happy paths.
- Accept interfaces, return structs; consumers usually define interfaces.
- Keep `main.go` thin; follow existing repo conventions.
- Benchmark hot paths; run `-race` for concurrency code.
- Contracts (signatures, config, errors, docs) as important as code itself.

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

This skill can hand off to:
- **code-review**: For reviewing Go code changes and pull requests.
- **testing-qa**: For Go testing strategy and benchmarking.
- **architecture-design**: For Go service and package design.
- **performance-optimization**: For Go-specific performance profiling and optimization.

---

## Reference Materials

- CONFIG, INTERFACES, ERRORS, LOGGING, DOCUMENTATION
- LAYOUT, BENCHMARKS, TESTING, CONCURRENCY, REVIEW-CHECKLIST
