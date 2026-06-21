# PMFI OpLend V2.2 — Security Audit

This standalone repository contains only the OpLend V2.2 security review, the exact reviewed Solidity source, the V2.2 test suite, audit documentation, dependency provenance, and reproducible security evidence.

## Review methodology

The review was AI-assisted and used the ETHSKILLS Audit methodology, supported by exact source analysis, Foundry regression tests, fuzz testing, stateful invariants, adversarial-token tests, reentrancy tests, Slither static analysis, and deployed-runtime correspondence verification.

This is not an independent audit-firm attestation and does not guarantee that the contracts are defect-free.

## Reviewed deployment

- Network: Base Mainnet, chain ID 8453
- Factory: 0xb2458426F7263B3Aec44ba6E3466bB4B5A175ccf
- Primary marketplace: 0xcC3E1C18b58eE8Ec6550C60b75d820E4b45e2D2F
- Base USDC: 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913
- Administrative Safe: 0x7C8d9ad4F51299b02755Ec13C018004008b45494
- Reviewed source commit: 37c5ce52e2714222c25f94d75c31522755cc6827
- PMFIOpLendingV22.sol SHA-256: c79797d82e6a294a690393b5512012989bd053e6d1b7c16b8ca5c1e5b233f79c

## Validation result

- 14 V2.2 test suites
- 71 tests passed
- 0 failed
- 0 skipped
- dedicated predictable-address prefunding regression: 3/3 passed
- Slither: the historical filtered run reported 0 results; a fresh unrestricted Slither 0.11.5 run reported 57 detector results. Both logs are preserved and explained in `STATIC-ANALYSIS.md`.
- local factory runtime: 21839 bytes
- clean-build local runtime hash: 078c25e80bdad655150a85ac64d807e26625941d1001586c02647358753c69f8
- deployed runtime: exact match after immutable normalization

## Repository contents

- [Audit report](AUDIT-REPORT.md)
- [Findings status](FINDINGS-STATUS.md)
- [Deployment correspondence](DEPLOYMENT.md)
- [Scope](SCOPE.md)
- [Methodology](methodology/ethskills-audit.md)
- [Dependency provenance](DEPENDENCIES.md)
- [Limitations](LIMITATIONS.md)
- [Static-analysis report](STATIC-ANALYSIS.md)
- [Remediation status](REMEDIATION-STATUS.md)
- [Open review items](findings/open-review-items.md)
- [Historical prefunding analysis](findings/predictable-vault-prefunding.md)
- [Reproduction commands](reproducibility/commands.md)
- [Test and static-analysis evidence](test-results/README.md)
- [Verification evidence](verification/README.md)
