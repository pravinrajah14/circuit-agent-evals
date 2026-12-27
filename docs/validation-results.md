# Reference validation results

## Original authoring results

A separate every-cycle solver was used to generate target trajectories for 17 long-running version 6 circuits, according to the author's project notes. An independent direct-integration check on seven free-running circuits agreed with those trajectories within 0.16%. A tighter-tolerance diagnostic across all 17 long-running circuits found a maximum discrepancy of about 0.107%.

These checks are complementary: the former compares against an independent numerical approach, and the latter tests sensitivity to integration tolerances within the same approach. Neither constitutes a proof of exactness.

Earlier local design iterations also recorded:

| Version | Reference pass count | Slowest local circuit | Worst normalized RMS error |
| --- | ---: | ---: | ---: |
| 1 | 20/20 | 9.5 s | 0.248% |
| 3 | 20/20 | 12.1 s | 0.208% |
| 4 | 20/20 | 9.8 s | Not recorded in the handoff |

These are historical authoring-note measurements on different circuit suites and runtimes; they are not a controlled speed comparison.

## Later local reference recheck

On December 26, 2026, the archived version 6 Python reference was rerun locally using 20 authored circuit fixtures and their stored expected trajectories. Each circuit was run sequentially in a separate reference process on macOS 15.6 (Apple Silicon, Python 3.10.5). CPU affinity was not enforced.

| Metric | Observed | Requirement |
| --- | ---: | ---: |
| Cases passing | 20/20 | All 20 |
| Maximum normalized RMS error | 0.189% | <= 1% at every node |
| Maximum wall-clock runtime | 6.19 s | <= 30 s per circuit |

Normalized RMS error is the root mean square difference between predicted and expected samples, normalized by the expected signal's peak-to-peak range. The maximum above is across all measured nodes and circuits. It is not the mean error. The time is the slowest observed circuit, not total execution time.

The local recheck was conducted after the original authoring work, with AI assistance. It is evidence of reference feasibility on the local machine, not a performance claim for other machines or a measured result for a coding agent. No external evaluation service was used for this recheck.

## Evidence limits

Original figures come from archived authoring notes and the project handoff; the later recheck comes from a local recorded result file. Raw waveforms, circuit names and structures, expected trajectories, reference solver and grading source are withheld. The independent C solver source was not recovered in full. Readers cannot reproduce these private benchmark measurements from the public write-up alone.
