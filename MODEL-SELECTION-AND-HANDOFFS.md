# Model Selection & Agent Handoff System

This document explains how the agent skills automatically select models based on task complexity and enable seamless handoffs between agents.

## Overview

The 7-agent skill suite uses **intelligent model routing** to optimize performance and cost:
- **Claude**: Complex analysis, architectural decisions, nuanced tradeoffs
- **GPT-5 mini**: Straightforward tasks, formatting, templates, simple validation

Each agent also defines clear **handoff paths** to other agents for tasks requiring specialized expertise.

---

## Model Selection Strategy

### Claude (Complex Tasks)

Use Claude when tasks require:
- **Novel thinking**: Architectural design, tradeoff analysis, complex problem solving
- **Nuanced analysis**: Security concerns, performance implications, edge cases
- **Context synthesis**: Combining multiple constraints or domains
- **Explanation depth**: Detailed reasoning, documented assumptions, alternatives

**Example triggers:**
- "Design a scalable multi-region architecture for..."
- "What are the tradeoffs between consistency and availability in..."
- "How do we handle graceful degradation when..."

### GPT-5 mini (Straightforward Tasks)

Use GPT-5 mini for:
- **Templates & scaffolding**: Constructors, test cases, boilerplate
- **Consistency checks**: Naming conventions, code formatting, style
- **Calculations**: Coverage percentages, performance metrics
- **Documentation formatting**: Examples, comments, API docs

**Example triggers:**
- "Generate a table-driven test template for..."
- "Format this API documentation..."
- "Create a constructor for this struct..."
- "Check if these variable names follow convention..."

---

## Agent Handoff Map

Each agent knows which agents to handoff to for specialized tasks:

### architecture-design
*System architecture and foundational decisions*

Hands off to:
- **go-style-guide** → Implementation after architecture is defined
- **deployment-devops** → Operationalization and production readiness
- **technical-writing** → Documenting decisions as ADRs

**When to handoff:** After architecture is defined, need implementation guidance or operational planning

---

### code-review
*Pull request review and feedback*

Hands off to:
- **testing-qa** → Test strategy review or coverage improvement
- **go-style-guide** → Go-specific patterns and conventions
- **performance-optimization** → Deep performance analysis

**When to handoff:** Code needs testing help, Go expertise, or perf investigation

---

### testing-qa
*Test design and quality practices*

Hands off to:
- **code-review** → Reviewing generated test code
- **performance-optimization** → Performance test design and benchmarks
- **go-style-guide** → Go testing patterns and benchmarks

**When to handoff:** Test code needs review, perf tests needed, or Go patterns required

---

### technical-writing
*Documentation and communication*

Hands off to:
- **architecture-design** → Documenting system design decisions
- **deployment-devops** → Operational runbooks and procedures
- **go-style-guide** → Go-specific docs (godoc, examples)

**When to handoff:** Need design documentation, operational procedures, or Go patterns

---

### performance-optimization
*Profiling and performance improvements*

Hands off to:
- **testing-qa** → Adding performance tests and benchmarks
- **go-style-guide** → Go performance patterns
- **code-review** → Reviewing optimized code

**When to handoff:** Need benchmarking, Go optimization, or code review

---

### deployment-devops
*Infrastructure and operations*

Hands off to:
- **architecture-design** → Infrastructure architecture and scaling strategy
- **technical-writing** → Documentation, runbooks, incident procedures
- **go-style-guide** → Go service deployment patterns

**When to handoff:** Need architecture, documentation, or Go service patterns

---

### go-style-guide
*Go-specific implementation*

Hands off to:
- **code-review** → Reviewing Go code changes
- **testing-qa** → Go testing and benchmarking strategy
- **architecture-design** → Service and package design
- **performance-optimization** → Go-specific profiling

**When to handoff:** Code needs review, testing help, architecture, or perf optimization

---

### cavecrew
*Context-saving subagent dispatcher — use instead of vanilla Explore/edit when compressed output matters*

Routes to:
- **cavecrew-investigator** → Locate code, symbols, callers — read-only, ~60% smaller output
- **cavecrew-builder** → Surgical edits ≤2 files — compressed output
- **cavecrew-reviewer** → Diff review — compressed output

**When to use:** Main thread context budget tight; want subagent results in 1/3 the tokens

---

## Orchestrators

Orchestrators coordinate skills. No Model Selection section — they delegate to skills that handle routing.

### steve
model: opus | Skills at `~/.agents/skills/`

Entry point for complex multi-skill tasks. Orchestrates all 7 skills + cavecrew + feature-dev. All output through caveman.

**Delegates to feature-dev when:** Task spans 3+ files or needs architecture + implementation + tests.

### feature-dev
model: opus

Specialist builder. Steve delegates multi-file features here. Workflow: cavecrew-investigator → architecture-design → go-style-guide + cavecrew-builder → testing-qa → cavecrew-reviewer → technical-writing.

**Escalates to Steve when:** Scope grows beyond brief, ambiguous requirements, or cavecrew-builder returns `too-big.`

---

## How to Use Model Selection & Handoffs

### For Users

When invoking an agent, specify complexity or ask for handoff:

```
@architecture-design Design a multi-service system with caching and async messaging
→ Automatically uses Claude for complex design

@code-review Review this Go code for correctness
→ Automatically uses GPT-5 mini for straightforward review, Claude for nuance

@testing-qa We need performance benchmarks for this hot path
→ Automatically hands off to @performance-optimization
```

### For Agent Implementations

Each SKILL.md now includes:

1. **Model Selection section**: Criteria for Claude vs GPT-5 mini
2. **Agent Handoffs section**: Which agents can be invoked next

When implementing agent logic, check:
- Is this a complex/novel task? → Route to Claude
- Is this straightforward/template-based? → Route to GPT-5 mini
- Does this need specialized expertise? → Handoff to relevant agent

### Handoff Protocol

All 7 skills emit a structured envelope when chaining to the next skill:

```
<handoff>
from: <skill>
to: <target>
artifacts: <ADR | API-spec | code | tests | benchmark-results | ...>
context: <key facts for next skill>
</handoff>
```

Orchestrators (steve, feature-dev) parse `to:` and pass `context:` verbatim to the next skill invocation.

Each skill also defines **Accepts From** — what it expects as input from upstream. See individual SKILL.md files.

**Example:**

```
<handoff>
from: architecture-design
to: go-style-guide
artifacts: API-spec, component-list
context: Three services: PaymentSvc, ReconcileSvc, NotifySvc. Async via NATS. PaymentSvc owns idempotency key. Error sentinel: ErrDuplicate for idempotency violations.
</handoff>
```

---

## Model Selection Decision Tree

Use this tree to decide which model to route to:

```
Is the task straightforward/formulaic?
├─ YES → GPT-5 mini (templates, formatting, simple validation)
└─ NO
   ├─ Is this Go-specific code patterns?
   │  └─ YES → go-style-guide (complexity depends on pattern type)
   ├─ Needs complex system thinking?
   │  └─ YES → Claude (architecture, tradeoffs, multi-layer design)
   ├─ Needs nuanced analysis?
   │  └─ YES → Claude (security, performance implications, edge cases)
   └─ Straightforward implementation?
      └─ YES → GPT-5 mini (templates, boilerplate, consistency checks)
```

---

## Cost & Performance Optimization

This approach optimizes for:

- **Cost**: GPT-5 mini for 60-70% of tasks (simpler, cheaper)
- **Quality**: Claude for 30-40% of tasks (complex, higher quality needed)
- **Speed**: GPT-5 mini faster for simple tasks; Claude acceptable for complex ones
- **Specialization**: Handoffs ensure expertise matches task requirements

**Typical workflow savings:**
- Simple code review: GPT-5 mini (seconds, low cost)
- Complex architecture: Claude (minutes, high value)
- Testing scaffold: GPT-5 mini (seconds)
- Performance investigation: Claude → handoff to testing-qa → GPT-5 mini

---

## Examples

### Example 1: Code Review → Testing

```
User: @code-review Review this test file for quality

Agent (code-review):
- Uses GPT-5 mini for straightforward test structure review
- Detects missing edge cases (complex task)
- Realizes full test strategy review needed
- Handoff → @testing-qa

Agent (testing-qa):
- Uses Claude for complex edge case strategy
- Uses GPT-5 mini for fuzz test template generation
- Returns comprehensive testing improvements
```

### Example 2: Architecture → Implementation

```
User: @architecture-design Design a payment processing system

Agent (architecture-design):
- Uses Claude for complex multi-domain design
- Designs async messaging, failure handling, reconciliation
- Produces architecture document
- Realizes Go implementation needed
- Handoff → @go-style-guide

Agent (go-style-guide):
- Uses Claude for complex API design decisions
- Uses GPT-5 mini for error sentinel templates
- Uses GPT-5 mini for constructor scaffolding
- Returns Go implementation guidelines
```

### Example 3: Performance Optimization Loop

```
User: @performance-optimization Profile this hot path

Agent (performance-optimization):
- Uses Claude for complex bottleneck analysis
- Suggests optimization strategy
- Realizes benchmarks needed
- Handoff → @testing-qa

Agent (testing-qa):
- Uses GPT-5 mini for benchmark template
- Uses Claude for complex performance test scenarios
- Handoff → code-review for implementation

Agent (code-review):
- Uses GPT-5 mini for straightforward review
- Uses Claude for performance implications
- Completes review
```

---

## Future Enhancements

Potential improvements to model selection and handoff system:

- **Cost tracking**: Monitor total cost across handoff chains
- **Feedback loop**: Track which model made better decisions for given task types
- **Dynamic routing**: Adjust model selection based on observed performance
- **Concurrent handoffs**: Start multiple specialists in parallel for complex tasks
- **Context compression**: Automatically summarize context when handing off

---

## Reference

For detailed model descriptions:
- **Claude**: Best for nuanced analysis, novel thinking, complex reasoning
- **GPT-5 mini**: Best for straightforward tasks, templates, consistency

For agent skills, see:
- Individual SKILL.md files in `~/.agents/skills/` — model selection and handoff sections
- `~/.agents/agents/` — orchestrator definitions (steve, feature-dev)
