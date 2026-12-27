# Technical report

## Starting point

The goal was to design an engineering problem that is substantially harder to solve than to verify. Transient circuit simulation fit that goal: circuit equations, initial conditions and sampled voltage trajectories provide a well-defined notion of correctness, but efficient simulation requires careful numerical choices.

Early designs explored short transients, sharp waveform edges and high-Q ringing. These stress different numerical behaviors: a method that gets a stable output may still introduce damping or phase error. Linear circuits also offer opportunities for exact propagation, so a suite dominated by linear cases would not adequately explore nonlinear simulation.

## Numerical motivation

Transient simulation tracks circuit state over time. Stiff differential equations can force explicit methods to use tiny stable steps. Lower-order implicit methods may instead be stable but inaccurate: oscillations can decay or shift in phase artificially. Higher-order implicit integration, such as Radau IIA, trades additional work per step for accuracy and stability.

Repeated nonlinear oscillations offer a different opportunity. When a waveform evolves much more quickly than its operating point, a solver can estimate changes across cycles and advance through several cycles at once. This requires care: the period, amplitude and operating point may drift, and a fixed-cycle extrapolation can accumulate substantial trajectory error.

The reference design used implicit integration and adaptive cycle acceleration. The task allowed other numerical approaches rather than requiring candidates to reproduce the reference algorithm.

## Task and grader design

The final authored specification had 20 test circuits, 17 of which span approximately 100,000 to 400,000 cycles. The constraints were:

| Requirement | Design |
| --- | --- |
| Implementation | Python standard library |
| Runtime | 30 seconds per circuit, one CPU core |
| Numerical accuracy | Normalized RMS error at most 1% at every probed node |
| Aggregation | Fraction of circuits that meet every requirement |

The grader checks the shape and validity of returned samples before evaluating numerical agreement. A circuit is successful only when every probed node satisfies the error threshold and the runtime falls within the limit. Timeouts, crashes and invalid output are failures.

This separation between correctness and speed is important: a fast approximation with unacceptable phase error should not pass, and a numerically accurate simulation that exceeds the time budget should not pass either.

## Reference validation

The reference was checked using tighter integration tolerances and independent direct-integration comparisons against a separate C solver. These checks were designed to identify errors attributable to the reference rather than the candidate. They also informed the selection of circuits and the runtime budget.

The original authoring notes record agreement within 0.16% for an independent every-cycle check of seven free-running circuits. A tighter-tolerance diagnostic across all 17 long circuits reported a maximum discrepancy of approximately 0.107%. A later local archival recheck on December 26 passed 20/20 cases, with a worst normalized RMS error of 0.189% and a slowest case of 6.19 seconds. The local timing is not measured on a controlled single-core or standardized machine. These checks are separate and should not be interpreted as identical measurements. See [the validation report](validation-results.md).

The original validation materials, circuit fixtures, reference code and grader are kept private. The full independent C implementation was not recovered in the available archive, so this write-up does not claim that the validation can be reproduced from this repository.

## Conclusions

I found the interaction between repeated oscillations, changing operating points and numerical accuracy particularly interesting. Designing the benchmark required considering not just whether a problem could be solved, but how to specify meaningful tolerances and verify the result fairly.

A natural next direction would be to study how acceleration error depends on the rate of operating-point drift and to compare numerical methods under equivalent resource constraints. This is an engineering design and validation project, not a model-training experiment or a report of external agent performance.
