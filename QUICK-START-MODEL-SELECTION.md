# Quick Start: Model Selection & Handoffs

## When to Use Each Model

### Use Claude for:
- "Design a multi-service architecture with..."
- "What are the tradeoffs between..."
- "How should we handle graceful degradation..."
- "Review this complex security concern..."
- "Optimize this complex algorithm..."

**Result:** Detailed analysis, multiple perspectives, documented reasoning

### Use GPT-5 mini for:
- "Generate a test template for..."
- "Create a constructor for this struct..."
- "Format this API documentation..."
- "Check naming conventions in..."
- "Generate a benchmark template..."

**Result:** Quick, straightforward output, templates, consistency checks

---

## Agent Handoff Examples

### Scenario 1: Building a Service
```
User: @architecture-design Design a payment service with retry logic and async reconciliation

↓ Claude designs system

@go-style-guide Create Go implementation for the payment service package

↓ Claude designs API, error contracts

@testing-qa Design test strategy for payment operations

↓ GPT-5 mini generates test templates, Claude designs edge cases

Complete: Service ready with architecture, implementation, and tests
```

### Scenario 2: Performance Issue
```
User: @performance-optimization Why is this endpoint slow?

↓ Claude analyzes, suggests profiling strategy

@testing-qa Add benchmarks to verify improvements

↓ GPT-5 mini generates benchmark templates

@code-review Code review of optimized implementation

↓ GPT-5 mini checks clarity, Claude checks performance implications

Complete: Optimized endpoint with verified improvements
```

### Scenario 3: Code Review
```
User: @code-review Review this pull request

↓ GPT-5 mini checks clarity and style
↓ Claude analyzes correctness and architecture

Detects missing tests → Hands off to @testing-qa

@testing-qa Verify test coverage is adequate

↓ GPT-5 mini generates test cases, Claude designs edge cases

Complete: Reviewed code with improved test coverage
```

---

## Handoff Network

```
steve ──────────────────── orchestrates all
  └── feature-dev ──────── 3+ file features
        ├── cavecrew-investigator  (locate, compressed)
        ├── cavecrew-builder       (edit ≤2 files, compressed)
        └── cavecrew-reviewer      (diff review, compressed)

skill graph:
  architecture-design ──→ go-style-guide, deployment-devops, technical-writing
  go-style-guide      ──→ code-review, testing-qa, architecture-design, performance-optimization
  code-review         ──→ testing-qa, go-style-guide, performance-optimization
  testing-qa          ──→ code-review, performance-optimization, go-style-guide
  performance-opt     ──→ testing-qa, go-style-guide, code-review
  deployment-devops   ──→ architecture-design, technical-writing, go-style-guide
  technical-writing   ──→ architecture-design, deployment-devops, go-style-guide
```

Each skill emits a `<handoff>` envelope when chaining; orchestrators parse and pass `context:` to next skill.

---

## Decision Tree: Pick the Right Model

```
Does this task have a clear template or format?
├─ YES → GPT-5 mini (e.g., constructor scaffolding)
└─ NO → Continue...

Does this require novel thinking or analysis?
├─ YES → Claude (e.g., architecture design)
└─ NO → Continue...

Is this straightforward implementation/formatting?
├─ YES → GPT-5 mini (e.g., test scaffolding)
└─ NO → Claude (e.g., complex algorithm optimization)
```

---

## How It Works

Each SKILL.md now has two key sections:

### 1. Model Selection
```markdown
## Model Selection

- **Claude**: Complex system design, novel thinking, tradeoffs
- **GPT-5 mini**: Templates, formatting, consistency checks
```

### 2. Agent Handoffs
```markdown
## Agent Handoffs

This skill can hand off to:
- **go-style-guide**: For Go-specific implementation
- **testing-qa**: For test strategy
- **code-review**: For reviewing generated code
```

### 3. Handoff Envelope
Skills emit this block when chaining:
```
<handoff>
from: <skill>
to: <target>
artifacts: <types>
context: <key facts>
</handoff>
```
Orchestrators (steve, feature-dev) parse `to:` and pass `context:` to next skill.

---

## Examples by Agent

### architecture-design
- **Claude**: Design multi-service, async patterns, failure handling
- **Hands off to**: go-style-guide (implement), deployment-devops (operate)

### code-review
- **GPT-5 mini**: Check naming, formatting, straightforward correctness
- **Claude**: Complex logic, security, performance implications
- **Hands off to**: testing-qa (coverage), performance-optimization (perf)

### testing-qa
- **GPT-5 mini**: Test templates, table-driven scaffolding
- **Claude**: Edge case strategy, complex test scenarios
- **Hands off to**: code-review (review tests), performance-optimization (perf tests)

### technical-writing
- **GPT-5 mini**: Format examples, comment templates
- **Claude**: Explain complex designs, write runbooks
- **Hands off to**: architecture-design (design docs), deployment-devops (operational docs)

### performance-optimization
- **Claude**: Bottleneck analysis, algorithm selection, concurrency design
- **GPT-5 mini**: Benchmark templates, allocation tracking
- **Hands off to**: testing-qa (add benchmarks), code-review (review changes)

### deployment-devops
- **Claude**: Failure scenarios, disaster recovery, multi-region strategy
- **GPT-5 mini**: Config templates, health check syntax
- **Hands off to**: technical-writing (runbooks), architecture-design (strategy)

### go-style-guide
- **Claude**: API design, error contracts, concurrency patterns
- **GPT-5 mini**: Constructor templates, test scaffolding
- **Hands off to**: code-review (review), testing-qa (tests), architecture-design (design)

---

## Cost & Time Optimization

**Typical outcomes:**
- 60-70% of work done by GPT-5 mini (fast, cheap)
- 30-40% of work done by Claude (slower, higher quality where needed)
- Handoffs ensure best tool for each subtask

**Example workflow:**
- Code review (GPT-5 mini): 2 minutes
- Complex logic review (Claude): 5 minutes
- Test strategy handoff (Claude + GPT-5 mini): 10 minutes
- **Total:** Better quality, reasonable time, optimized cost

---

## See Also

- [MODEL-SELECTION-AND-HANDOFFS.md](./MODEL-SELECTION-AND-HANDOFFS.md) - Full documentation
- Individual SKILL.md files in `~/.agents/skills/` - Detailed guidance
- `~/.agents/agents/` - Orchestrator definitions (steve, feature-dev)
