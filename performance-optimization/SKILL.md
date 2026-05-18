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
- Benchmark is the only truth; profile before and after.
- Identify hot paths with profilers; don't use intuition.
- Allocations matter: memory and GC pressure dominate latency.
- Bottlenecks: algorithmic complexity, lock contention, I/O. Fix one at a time.
- Clarity > speed; trade off only when measured and worth it.
- Cache for scaling; understand invalidation cost.
- Batch operations; avoid one-at-a-time processing.
- Concurrency: not always faster; measure overhead.
- Monitor production; lab improvements don't always translate.

## Workflow

1. **Understand problem**: What's slow? Real problem or concern? Target performance?
2. **Baseline**: Benchmark in consistent conditions; capture numbers before changes.
3. **Profile**: CPU and memory profilers; identify hot paths; use production conditions.
4. **Root cause**: Algorithmic, lock contention, GC, I/O, network, computational?
5. **Optimize**: One change at a time; prefer algorithmic over micro-optimizations.
6. **Measure**: Compare before/after; verify in real usage; repeat.
7. **Monitor**: Regression testing, production metrics, periodic re-measurement.

5. **Optimize with evidence.**
   - Make one change at a time; measure impact
   - Prefer algorithmic improvements over micro-optimizations
   - Prefer clarity over speed unless speed matters
   - Test optimizations with realistic workloads

## Model Selection

- **Claude**: Complex bottleneck analysis, algorithm optimization, concurrency design, production profiling scenarios.
- **GPT-5 mini**: Benchmark template generation, allocation tracking, simple optimization suggestions.

## Agent Handoffs

This skill can hand off to:
- **testing-qa**: For adding performance tests and benchmarks to test suite.
- **go-style-guide**: For Go-specific performance patterns and optimization.
- **code-review**: For reviewing performance-related code changes.

---

## Reference Materials

- PROFILING, BENCHMARKING, ALLOCATIONS, ALGORITHMS
- CONCURRENCY, CACHING, IO-OPTIMIZATION, LOCKS, MICRO-OPTIMIZATIONS, PRODUCTION-MONITORING
