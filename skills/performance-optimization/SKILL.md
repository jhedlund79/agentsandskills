---
name: performance-optimization
description: Performance profiling, optimization, and benchmarking.
license: Apache-2.0
metadata:
  author: "Jason Hedlund"
  version: "1.0.0"
---

# Performance & Optimization Skill

## TL;DR

- Measure first, optimize second; avoid premature optimization.
- Benchmark only truth; profile before/after.
- Identify hot paths with profilers; no intuition.
- Allocations matter: memory/GC pressure dominate latency.
- Bottlenecks: algorithmic complexity, lock contention, I/O. Fix one at time.
- Clarity > speed; trade off only when measured/worth it.
- Cache for scaling; understand invalidation cost.
- Batch ops; avoid one-at-a-time processing.
- Concurrency: not always faster; measure overhead.
- Monitor production; lab improvements don't always translate.

## Workflow

1. **Understand problem**: What's slow? Real problem or concern? Target performance?
2. **Baseline**: Benchmark in consistent conditions; capture numbers before changes.
3. **Profile**: CPU/memory profilers; identify hot paths; use production conditions.
4. **Root cause**: Algorithmic, lock contention, GC, I/O, network, computational?
5. **Optimize**: One change at time; prefer algorithmic over micro-optimizations.
6. **Measure**: Compare before/after; verify in real usage; repeat.
7. **Monitor**: Regression testing, production metrics, periodic re-measurement.

5. **Optimize with evidence.**
   - One change at time; measure impact
   - Prefer algorithmic over micro-optimizations
   - Prefer clarity over speed unless speed matters
   - Test with realistic workloads

## Model Selection

- **Claude**: Complex bottleneck analysis, algorithm optimization, concurrency design, production profiling.
- **GPT-5 mini**: Benchmark template gen, allocation tracking, simple optimization suggestions.

## Agent Handoffs

Skill hands off to:
- **testing-qa**: Add performance tests/benchmarks to test suite.
- **go-style-guide**: Go-specific performance patterns/optimization.
- **code-review**: Review performance-related code changes.

## Handoff Protocol

### Envelope Format
Append when handing off:

```
<handoff>
from: performance-optimization
to: <target>
artifacts: <benchmark-results | profiling-report | optimization-applied>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **code-review**: Performance findings with file:line locations and profiling targets.
- **go-style-guide**: Hot paths, allocation-heavy areas, concurrency concerns.

### Context to Pass
- → **testing-qa**: Benchmarks to add; regression thresholds to enforce.
- → **code-review**: Optimized code for review; before/after benchmark numbers.
- → **go-style-guide**: Go-specific patterns applied (sync.Pool, preallocation, zero-copy).

---

## Reference Materials

- PROFILING, BENCHMARKING, ALLOCATIONS, ALGORITHMS
- CONCURRENCY, CACHING, IO-OPTIMIZATION, LOCKS, MICRO-OPTIMIZATIONS, PRODUCTION-MONITORING