# Developer Workflow Agent Suite

7 opinionated agent skills + 2 orchestrator agents covering the full development lifecycle: architecture, implementation, testing, code review, technical writing, performance, and deployment.

## Skills

| Skill | Purpose |
|---|---|
| `architecture-design` | System planning, API design, ADRs, foundational decisions |
| `go-style-guide` | Go engineering: packages, errors, config, testing, benchmarks |
| `code-review` | Collaborative PR feedback, correctness, maintainability |
| `testing-qa` | Test design, edge cases, benchmarks, QA strategy |
| `technical-writing` | READMEs, API docs, ADRs, godoc, runbooks |
| `performance-optimization` | Profiling, benchmarking, optimization |
| `deployment-devops` | Infrastructure, observability, safe deployments |

## Orchestrators

| Agent | Model | Purpose |
|---|---|---|
| `steve` | opus | Master orchestrator. Coordinates all skills + cavecrew. Entry point for complex tasks. |
| `feature-dev` | opus | Specialist builder. Steve delegates 3+ file features here. |

## Directory Structure

```
agentsandskills/
├─ agents/
│  ├─ steve.md              # orchestrator — symlinked from ~/.agents/agents/steve.md
│  └─ feature-dev.md        # orchestrator — symlinked from ~/.agents/agents/feature-dev.md
├─ skills/
│  ├─ architecture-design/
│  │  ├─ SKILL.md
│  │  └─ references/        # REQUIREMENTS, BOUNDARIES, APIS, ...
│  ├─ code-review/
│  │  ├─ SKILL.md
│  │  └─ references/        # SCOPE, CLARITY, CORRECTNESS, ...
│  ├─ go-style-guide/
│  │  ├─ SKILL.md
│  │  └─ references/        # CONFIG, INTERFACES, ERRORS, LOGGING, ...
│  ├─ testing-qa/
│  │  ├─ SKILL.md
│  │  └─ references/        # UNIT-TESTING, EDGE-CASES, MOCKING, ...
│  ├─ technical-writing/
│  │  ├─ SKILL.md
│  │  └─ references/        # READMES, ADRS, GODOC, RUNBOOKS, ...
│  ├─ performance-optimization/
│  │  ├─ SKILL.md
│  │  └─ references/        # PROFILING, BENCHMARKING, ALLOCATIONS, ...
│  └─ deployment-devops/
│     ├─ SKILL.md
│     └─ references/        # DEPLOYMENT, METRICS, TRACING, RUNBOOKS, ...
├─ MODEL-SELECTION-AND-HANDOFFS.md
├─ QUICK-START-MODEL-SELECTION.md
└─ README.md
```

## External Structure (`~/.agents/`)

Skills and agents are symlinked into `~/.agents/` for discovery:

```
~/.agents/
├─ agents/
│  ├─ steve.md              → agentsandskills/agents/steve.md
│  ├─ feature-dev.md        → agentsandskills/agents/feature-dev.md
│  ├─ cavecrew-investigator.md
│  ├─ cavecrew-builder.md
│  └─ cavecrew-reviewer.md
└─ skills/
   ├─ architecture-design   → agentsandskills/skills/architecture-design
   ├─ code-review           → agentsandskills/skills/code-review
   ├─ go-style-guide        → agentsandskills/skills/go-style-guide
   ├─ testing-qa            → agentsandskills/skills/testing-qa
   ├─ technical-writing     → agentsandskills/skills/technical-writing
   ├─ performance-optimization → agentsandskills/skills/performance-optimization
   ├─ deployment-devops     → agentsandskills/skills/deployment-devops
   ├─ caveman/              # communication compression
   ├─ caveman-commit/       # commit message generation
   ├─ caveman-compress/     # file compression script
   ├─ caveman-review/       # PR review comments
   ├─ caveman-stats/        # token usage stats
   ├─ caveman-help/         # quick reference
   └─ cavecrew/             # subagent dispatch guide
```

## Model Routing

Skills route to Claude or GPT-5 mini based on task complexity:

- **Claude** — architecture, tradeoff analysis, complex logic, security, perf investigation
- **GPT-5 mini** — templates, formatting, scaffolding, consistency checks

## Handoff Protocol

Skills chain via a structured envelope:

```
<handoff>
from: <skill>
to: <target>
artifacts: <ADR | code | tests | benchmark-results | ...>
context: <key facts for next skill>
</handoff>
```

Each skill defines `## Handoff Protocol` with `Accepts From` and `Context to Pass` per target. Orchestrators parse `to:` and pass `context:` to the next skill invocation.

See [MODEL-SELECTION-AND-HANDOFFS.md](MODEL-SELECTION-AND-HANDOFFS.md) for full handoff map and examples.

## Installing

Symlink skills and agents into `~/.agents/`:

```bash
# Skills
for s in architecture-design code-review go-style-guide testing-qa technical-writing performance-optimization deployment-devops; do
  ln -s /path/to/agentsandskills/skills/$s ~/.agents/skills/$s
done

# Orchestrators
mkdir -p ~/.agents/agents
ln -s /path/to/agentsandskills/agents/steve.md ~/.agents/agents/steve.md
ln -s /path/to/agentsandskills/agents/feature-dev.md ~/.agents/agents/feature-dev.md
```

Cavecrew agents (`cavecrew-investigator`, `cavecrew-builder`, `cavecrew-reviewer`) and caveman skills install separately from the [caveman repo](https://github.com/JuliusBrussee/caveman).

## Compatibility

- **Go guidance**: Go 1.21+ (`errors.Join`, `log/slog`)
- **Conventions**: Existing project conventions win over these guidelines

## License

Apache-2.0
