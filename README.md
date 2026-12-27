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

## What I learned

A useful numerical benchmark needs a credible reference, explicit accuracy and runtime requirements, and cases that stress meaningful numerical failure modes. A computational shortcut is only useful if it preserves the trajectory sufficiently well at every measured node.

- [Technical report](docs/technical-report.md): motivation, numerical methods, task design and validation.
- [Design iterations](docs/version-history.md): how the problem evolved.
- [Contributions and scope](docs/contributions.md): what this project represents.

## Repository scope

This is a public write-up of my own project work, not a runnable release of the assessment. The original solver, grader, circuit fixtures and expected trajectories remain private. No external agent submissions or evaluation results are included. No model was trained.
