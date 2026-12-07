# Sensor Stream Scaling

**Keeping Up at Scale: Single-Threaded, Vector, and Parallel Processing of
Real-Time Industrial Sensor Data in C++ and Fortran**

Undergraduate research project, Department of Computer Science, University of Houston
Advisor: Dr. Ernst Leiss

## Overview
Industrial systems such as drilling rigs, power grids and flood-monitoring
networks process readings from thousands of sensors in real time. This project
measures how far single-threaded, vectorized and parallel implementations scale
on that workload, and compares C++ with Fortran.

Every implementation runs the same per-sensor workload: a moving average over
recent readings plus a threshold alert.

## Status
Setup and planning (Fall 2026). Implementation begins Spring 2027.
See [docs/scope.md](docs/scope.md) for scope and milestones.

## System design


![System design](docs/Sensor%20Stream%20Scaling%20-%20System%20Design.png)



## Repository layout
| Folder | Contents |
|---|---|
| `sim/` | Sensor simulator |
| `src/cpp/baseline/` | Single-threaded C++ baseline |
| `src/cpp/parallel/` | Parallel C++ version (OpenMP) |
| `src/cpp/vectorized/` | Vectorized C++ version |
| `src/fortran/` | Fortran versions, single-threaded and parallel |
| `tests/` | Correctness tests against the baseline |
| `bench/` | Benchmark scripts |
| `results/` | Raw timing and memory results (CSV) |
| `analysis/` | Scripts that produce graphs from the results |
| `docs/` | Scope, design diagram, notes and reports |

## Build and run
Coming in Spring 2027.

## Hardware
To be recorded once benchmarking begins (CPU model, core counts, RAM, OS).
