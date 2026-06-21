# Test and Static-Analysis Evidence

## Build and test evidence

- `format-check.log` — formatting validation
- `build-sizes.log` — optimized Via IR build and contract sizes
- `v22-full-suite.log` — 14 suites and 71 passing tests
- `prefund-regression.log` — focused 3-test prefunding regression

## Static-analysis evidence

- `slither-historical-filtered-2026-06-15.log` — historical VPS run
  reporting zero results; complete invocation was not preserved
- `slither-raw-0.11.5.log` — fresh unrestricted Slither 0.11.5 output
  reporting 57 detector results
- `slither-detector-summary.txt` — unique detector classes from the
  unrestricted run

See [`STATIC-ANALYSIS.md`](../STATIC-ANALYSIS.md) for interpretation and
limitations.
