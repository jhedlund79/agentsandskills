# Developer Workflow Agent Suite

A comprehensive collection of specialized agent skills covering the entire developer workflow, from architecture and design through implementation, testing, code review, technical writing, performance optimization, and deployment.

## What this is

This repository packages a suite of **7 opinionated agent skills** for the complete development lifecycle:

1. **Architecture & Design** — System planning, API design, ADRs, and foundational decisions
2. **Implementation** — Go-specific engineering guidance (originally the go-style-guide)
3. **Code Review** — Systematic, collaborative feedback on code changes
4. **Testing & QA** — Effective test design and quality practices
5. **Technical Writing** — READMEs, API docs, ADRs, and code comments
6. **Performance & Optimization** — Profiling, benchmarking, and optimization
7. **Deployment & DevOps** — Safe deployments, infrastructure, and operations

Each skill is designed to be useful to both human engineers and coding agents.

## Opinionated by design

These guides reflect practical preferences for clarity, maintainability, and production readiness. They are not intended as universal standards.

The goal is consistency across projects. If your repository has established conventions, those should still win.

## What we emphasize

- **Architecture:** constraints-first design, explicit boundaries, documented decisions
- **Implementation:** testability-first design, reusable packages, production readiness
- **Code Review:** collaborative teaching, clarity, maintainability
- **Testing:** behavior-driven tests, edge case coverage, confidence in quality
- **Writing:** documentation that stays synchronized, explains intent, provides examples
- **Performance:** measurement-driven optimization, profiling, evidence-based decisions
- **Operations:** infrastructure as code, observability, safe deployments

## Intelligent Model Routing & Agent Handoffs

The suite uses **complexity-based model selection** to optimize cost and quality:

- **Claude** handles complex analysis: architecture design, tradeoff evaluation, nuanced security/performance concerns
- **GPT-5 mini** handles straightforward tasks: templates, formatting, simple validation, consistency checks

**Agent handoffs** enable seamless workflow:
- Each agent knows which specialized agents to invoke for specific needs
- Architecture design → Go implementation → Code review → Testing
- Performance optimization → Benchmarking → Code review in a single flow

See [MODEL-SELECTION-AND-HANDOFFS.md](MODEL-SELECTION-AND-HANDOFFS.md) for detailed handoff map and examples.

## Skills Location

Skills are now located in `/Users/jason/workspace/agentsandskills/`:

```text
/Users/jason/workspace/agentsandskills/
  ├─ architecture-design/
  │  ├─ SKILL.md
  │  └─ references/
  ├─ code-review/
  │  ├─ SKILL.md
  │  └─ references/
  ├─ testing-qa/
  │  ├─ SKILL.md
  │  └─ references/
  ├─ technical-writing/
  │  ├─ SKILL.md
  │  └─ references/
  ├─ performance-optimization/
  │  ├─ SKILL.md
  │  └─ references/
  ├─ deployment-devops/
  │  ├─ SKILL.md
  │  └─ references/
  └─ go-style-guide/
     ├─ SKILL.md
     └─ references/
```

See [AGENTS.md](AGENTS.md) for a complete overview of all available agents.

## Installing the agents

### Install the complete suite

#### Manual install (recommended):
Copy skills from the repository to either:
- Your repository's `.agents/skills/` directory
- Your user-level `~/.agents/skills/` directory

Example:
```bash
cp -r /path/to/agentsandskills/{architecture-design,code-review,testing-qa,technical-writing,performance-optimization,deployment-devops,go-style-guide} ~/.agents/skills/
```

### Install individual agents

Copy individual skill directories:

```bash
# Copy a single agent
cp -r /path/to/agentsandskills/architecture-design ~/.agents/skills/
cp -r /path/to/agentsandskills/code-review ~/.agents/skills/
cp -r /path/to/agentsandskills/testing-qa ~/.agents/skills/
```

Once installed, use the agents by their skill identifiers: `architecture-design`, `code-review`, `testing-qa`, `technical-writing`, `performance-optimization`, `deployment-devops`, or `go-style-guide`.

## Compatibility notes

The agents assume modern development practices. When applying to projects with
older language versions or tools:

- **Go guidance:** Go 1.21+ for modern features like `errors.Join` and `log/slog`
- **General guidance:** Adapt recommendations to your project's actual constraints
- **Team conventions:** Use existing project conventions over these guidelines

## Available agents and their reference materials

See [AGENTS.md](AGENTS.md) for a complete overview of all agents and their use cases.

Each agent has detailed reference documents on specific topics. Agents start with
`SKILL.md` and read only the `references/*.md` files needed for the current task:

**Architecture & Design:** REQUIREMENTS, BOUNDARIES, APIS, DOMAIN-DRIVEN-DESIGN, COMPOSITION, CACHING, ASYNC-MESSAGING, CONSISTENCY, OBSERVABILITY, EVOLUTION, ADRS

**Code Review:** SCOPE, TESTS, CLARITY, CORRECTNESS, PERFORMANCE, MAINTAINABILITY, SECURITY, COMMUNICATION, STANDARDS

**Testing & QA:** UNIT-TESTING, TEST-DESIGN, COVERAGE, INTEGRATION-TESTING, ERROR-TESTING, EDGE-CASES, MOCKING, FLAKINESS, PERFORMANCE-TESTING, ADVANCED-TESTING

**Technical Writing:** READMES, API-DOCUMENTATION, ADRS, CODE-COMMENTS, GODOC, EXAMPLES, RUNBOOKS, WRITING-STYLE

**Performance & Optimization:** PROFILING, BENCHMARKING, ALLOCATIONS, ALGORITHMS, CONCURRENCY, CACHING, IO-OPTIMIZATION, LOCKS, MICRO-OPTIMIZATIONS, PRODUCTION-MONITORING

**Deployment & DevOps:** DEPLOYMENT, INFRASTRUCTURE, SCALING, CONFIGURATION, SECRETS, LOGGING, METRICS, TRACING, HEALTH-CHECKS, ALERTING, RUNBOOKS, INCIDENT-RESPONSE

**Go Style Guide (Implementation):** CONFIG, INTERFACES, ERRORS, LOGGING, DOCUMENTATION, LAYOUT, BENCHMARKS, TESTING, CONCURRENCY, REVIEW-CHECKLIST

## Contributing

Contributions are welcome. Please read
[CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under [Apache-2.0](../LICENSE).
