# Project Scope

## Workload (fixed for every implementation)
- Per sensor: moving average over the last W readings + threshold alert
- Inputs set at run time: sensor count, reading rate, window size, data pattern
  (steady, trending, spikes)

## Implementations
1. Single-threaded C++ (baseline)
2. Parallel C++ (OpemMP)
3. Vectorized C++ (compiler auto-vectorization; hand-written SIMD only if time allows)
4. Fortran, single-threaded and parallel

## Minimum finished project (Spring 2027, Week 8)
- Simulator + baseline + parallel version, all producing matching results
- Baseline real-time limit measured
- Parallel measured on 1, 2, 4, 8 cores
- Graphs + 2–3 page progress report

## Full project (Week 15)
- Vectorized and Fortran versions added
- Full benchmarks across sensor counts, reading rates, window sizes, core counts
- Final report + presentation

## If the schedule slips
- Vectorized and Fortran versions move to Summer 2027

## Out of scope (for now)
- More complex processing beyond averages and alerts
- GPU implementations

## Open questions (for advisor)
- How much should data layout in memory factor in?
- Is a university computing cluster available?
- Recommended real sensor dataset, or are simulated streams enough?
- Is there a license the code should use?
- How often should we meet in spring, and what do you want to see at each check-in?
