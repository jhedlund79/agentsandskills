# Profiling & Identification

You can't optimize what you don't measure. Start with profiling.

## TL;DR

- Profile before optimizing; intuition is often wrong
- Use CPU profilers to find where time is spent
- Use memory profilers to find allocations and leaks
- Profile in realistic conditions; lab ≠ production
- Understand the cost of profiling itself; it adds overhead

## CPU Profiling

CPU profiles show where the program spends time:

### How to Profile
```bash
# Go example
go test -cpuprofile=cpu.prof -bench=. ./...
go tool pprof cpu.prof

# Other languages have similar tools
```

### Interpreting Results
- Top of the profile: hot paths (where time is spent)
- Flamegraph: parent-child relationships and call hierarchy
- Focus on the hottest functions that you can change

### What to Look For
- Functions on the critical path
- Unexpected hot functions (did you expect this?)
- Functions called repeatedly in a loop
- Opportunities for algorithmic improvements

## Memory Profiling

Memory profiles show allocations and memory usage:

### What to Look For
- Large allocations in hot paths
- Repeated allocations of the same object
- Objects that aren't freed (leaks)
- Garbage collection pressure

### Tools & Techniques
- Memory profiler: where are allocations happening?
- Heap snapshots: what's using memory right now?
- Leak detectors: are objects being freed?

## Realistic Profiling

Lab profiles don't always match production:

### Considerations
- Production workloads are different from tests
- Concurrency and contention differ
- Cache behavior differs (CPU caches, TLB, etc.)
- Network latency affects I/O patterns

### Best Practice
- Profile production or production-like workloads
- Use sampled profiling to reduce overhead
- Correlate profiles with business metrics
