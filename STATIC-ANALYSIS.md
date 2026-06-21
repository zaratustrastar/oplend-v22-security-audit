# Static Analysis

## Summary

Two Slither outputs are preserved in this repository.

### Historical filtered run

The original VPS evidence dated June 15, 2026 reports:

- 21 contracts analyzed
- 101 available detectors
- 0 results

The output log does not record the complete command-line invocation.
The original project README documented:

    slither . --exclude-dependencies

Because the exact historical invocation and any additional detector
selection were not preserved, this repository does not represent the
historical zero-result output as an unrestricted all-detector scan.

Evidence:

- `test-results/slither-historical-filtered-2026-06-15.log`

### Fresh unrestricted run

A fresh run from the standalone repository using Slither 0.11.5 and:

    slither .

reported:

- 21 contracts analyzed
- 101 available detectors
- 57 detector results
- 17 detector classes

Evidence:

- `test-results/slither-raw-0.11.5.log`
- `test-results/slither-detector-summary.txt`

## Interpretation

The 57 raw detector results are static-analysis signals, not 57
confirmed exploitable vulnerabilities.

The raw output includes several categories:

1. dependency and library notices involving the vendored OpenZeppelin
   contracts, including arithmetic-pattern, assembly, pragma,
   low-level-call, naming, and compiler-version detectors;

2. protocol design notices, including timestamp comparisons required for
   funding, repayment, expiry, and settlement deadlines;

3. balance-delta validation patterns used to reject unusual ERC-20
   transfer behavior;

4. reentrancy-family signals caused by external token interactions and
   state/balance checks;

5. maintainability observations such as cyclomatic complexity and naming
   conventions.

The reentrancy and token-transfer paths were separately reviewed and
covered by dedicated adversarial and callback regression tests. Those
tests are included in this repository and passed as part of the complete
71-test suite.

The raw output is retained without suppression so reviewers can inspect
every detector result directly.

## Security-review statement

This repository does not claim that an unrestricted Slither run produced
zero results.

The security conclusion is based on the combination of:

- manual and AI-assisted source review;
- exact reviewed-source preservation;
- 71 passing regression, boundary, adversarial, fuzz, and invariant
  tests;
- dedicated reentrancy and token-behavior tests;
- 3 passing predictable-address prefunding tests;
- transparent raw static-analysis output;
- exact local runtime reproduction;
- deployed-runtime correspondence evidence.

Static analysis does not prove the absence of vulnerabilities.
