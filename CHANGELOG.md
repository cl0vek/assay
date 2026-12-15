# Changelog

## 0.1.0

- `Check` records with assertions for booleans, integers, floats (exact,
  absolute and relative tolerance, NaN-aware), byte strings and text (first
  difference, escaped context, line diff), sequences, `Option` and `Result`.
- Sections, table rows with a failed-row count, notes shown only on failure,
  and a limit on the failures described.
- `diff_lines`: a minimal line diff (Myers) with a bounded fallback.
- Golden files with an update mode switched on by `ASSAY_UPDATE`.
- `fork_child`, `child_stops` and `child_completes` for code that must trap.
- `Rng`: SplitMix64.
- Property tests: `prop_next` loop, seed from `ASSAY_SEED`, edge-biased
  generators for integers, floats, byte strings, ASCII, UTF-8, sequences,
  permutations and weighted choices, and shrinking of failing cases through
  the recorded choice stream.
- Benchmarks: calibrated sampling, min/median/mean/stddev, throughput,
  `bench_keep`, and `bench_compare` with a noise warning.
