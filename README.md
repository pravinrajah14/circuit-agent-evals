# Circuit Agent Evaluation

An AI coding benchmark I designed around a numerical computing problem: building an accurate and efficient transient circuit simulator using only standard-library Python.

I wanted to explore how to construct a meaningful coding-agent evaluation where the solution must satisfy both a correctness constraint and a computational budget, rather than simply produce code that runs.

## Benchmark design

- 20 authored circuits, including 17 long-running nonlinear cases spanning roughly 100,000 to 400,000 oscillation cycles.
- 30-second runtime limit per circuit on one CPU core.
- At most 1% normalized RMS error at every probed node.
- An automated grader that checks output validity, runtime and numerical error independently for each case.

## Numerical approach

The reference design used higher-order implicit integration and adaptive cycle acceleration. Long-running nonlinear oscillators are challenging because a changing operating point can alter the period and amplitude, making naive cycle skipping inaccurate.

I worked on the task specification, circuit selection, grading rules and reference validation. The validation approach included tighter integration tolerances and comparison with a separate C solver. Implementation and research were AI-assisted.

## Results: reference validation

These are numerical validation results for the solver and circuit suite I developed, not scores from external agent evaluations.

| Check | Result |
| --- | ---: |
| Independent direct integration of 7 free-running circuits (original authoring notes) | Agreement within 0.16% |
| Tighter-tolerance diagnostic on 17 long-running circuits (original authoring notes) | Maximum discrepancy 0.107% |
| Local reference recheck on all 20 version 6 circuits (Dec 26) | 20/20 passed |
| Worst normalized RMS error in local recheck | 0.189% (limit: 1%) |
| Slowest local circuit | 6.19 s (limit: 30 s) |

The December 26 recheck was a later AI-assisted verification of the archived reference, run sequentially on an Apple Silicon Mac with Python 3.10.5. Local wall-clock timing is hardware-dependent; CPU affinity was not enforced. These results establish feasibility for the local reference on this finite test suite, not general simulator performance.

See [validation results](docs/validation-results.md) for details, measurement definitions and limitations.

## What I learned

A useful numerical benchmark needs a credible reference, explicit accuracy and runtime requirements, and cases that stress meaningful numerical failure modes. A computational shortcut is only useful if it preserves the trajectory sufficiently well at every measured node.

- [Technical report](docs/technical-report.md): motivation, numerical methods, task design and validation.
- [Design iterations](docs/version-history.md): how the problem evolved.
- [Contributions and scope](docs/contributions.md): what this project represents.

## Repository scope

This is a public write-up of my own project work, not a runnable release of the assessment. The original solver, grader, circuit fixtures and expected trajectories remain private. No external agent submissions or third-party evaluation results are included. No model was trained.
