# PMFI OpLend V2.2 — Audit Report

> **Static-analysis clarification:** The historical filtered Slither run reported 0 results, while a fresh unrestricted Slither 0.11.5 run reported 57 detector results. Both outputs are preserved; see `STATIC-ANALYSIS.md`.


## Audit status

An AI-assisted smart-contract security audit was performed using the
[ETHSKILLS Audit skill](https://ethskills.com/audit/SKILL.md).

The audit was supplemented with:

- Foundry unit and regression tests;
- 1,000-run fuzz tests;
- 256-run, 50-call-depth stateful invariant tests;
- adversarial ERC-20 tests;
- reentrancy callback tests;
- Slither static analysis;
- deployed-bytecode correspondence verification;
- manual review and dedicated finding regression tests.

## Scope

Network:

- Base Mainnet
- Chain ID 8453

Factory:

- `0xb2458426F7263B3Aec44ba6E3466bB4B5A175ccf`
- https://basescan.org/address/0xb2458426F7263B3Aec44ba6E3466bB4B5A175ccf#code

Primary marketplace:

- `0xcC3E1C18b58eE8Ec6550C60b75d820E4b45e2D2F`
- https://basescan.org/address/0xcC3E1C18b58eE8Ec6550C60b75d820E4b45e2D2F#code

Settlement asset:

- Base USDC
- `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`

Administrative Safe:

- `0x7C8d9ad4F51299b02755Ec13C018004008b45494`

Reviewed source revision:

- `37c5ce52e2714222c25f94d75c31522755cc6827`

Source SHA-256:

- `c79797d82e6a294a690393b5512012989bd053e6d1b7c16b8ca5c1e5b233f79c`

## Components reviewed

The reviewed V2.2 source contains the connected OpLend system:

- PMFIPositionFactoryV22;
- PMFIPositionVaultV22;
- PMFILegTokenV22 P and N position tokens;
- PMFIPrimaryMarketplaceV22.

The factory and marketplace were treated as one connected security
system because position creation, primary funding, P-token inventory,
repayment and settlement depend on their cross-contract accounting.

## Protocol model

OpLend is an option-based collateral funding primitive rather than a
conventional price-liquidated loan.

A borrower locks allowlisted ERC-20 collateral and defines:

- target USDC to raise;
- fixed total repayment;
- funding deadline;
- repayment deadline.

If the funded position is fully repaid, P holders receive USDC and the
borrower recovers the corresponding collateral.

If the position is not repaid, P holders receive protocol-accounted
collateral. Non-repayment does not create additional wallet debt.

The system intentionally does not use:

- a collateral-price oracle for settlement;
- health factors;
- price-triggered liquidations;
- variable debt;
- access to unrelated borrower wallet assets.

## Validation result

Fresh complete V2.2 execution:

- 14 test suites;
- 71 tests passed;
- 0 tests failed;
- 0 tests skipped.

Dedicated predictable-address prefunding execution:

- 3 tests passed;
- 0 tests failed;
- 0 tests skipped.

The stateful invariant suite completed:

- 256 runs per invariant;
- 12,800 handler calls per invariant;
- zero handler reverts;
- zero discarded calls.

## Validated security properties

The executable suites validate, among other properties:

- strict collateral allowlisting;
- exact inbound collateral transfers;
- exact marketplace USDC payouts;
- exact repayment transfers;
- full-repayment enforcement;
- partial funding accounting;
- cumulative primary-sale pricing;
- binary USDC-or-collateral settlement;
- tracked settlement pools;
- borrower refund accounting;
- donation isolation;
- predictable-address prefunding isolation;
- P and N supply conservation;
- reentrancy protection;
- atomic behavior under failed token transfers;
- deadline boundaries;
- purchase and creation pause behavior;
- existing-position continuity after collateral delisting.

## Raw balances and economic accounting

Raw ERC-20 balances are intentionally separate from protocol-accounted
assets.

A token transfer sent directly to a vault may increase the raw token
balance without increasing:

- accounted collateral;
- P supply;
- N supply;
- marketplace inventory;
- borrower refund rights;
- lender redemption rights;
- tracked USDC or collateral pools.

A raw balance difference is not, by itself, an additional protocol
claim.

## Finding status

The consolidated finding status is documented in:

- [FINDINGS-STATUS.md](FINDINGS-STATUS.md)

The predictable-address prefunding review is documented in:

- [findings/predictable-vault-prefunding.md](findings/predictable-vault-prefunding.md)

Items requiring further focused review are documented in:

- [findings/open-review-items.md](findings/open-review-items.md)

## Audit status and limitations

This package includes an AI-assisted smart-contract security audit
performed using the ETHSKILLS Audit skill, together with Foundry unit,
regression, fuzz and invariant testing, Slither static analysis, and
deployed-bytecode correspondence checks.

This was not a traditional manual audit engagement performed by an
external audit firm. AI-assisted review, automated analysis and testing
can miss vulnerabilities, and this package does not guarantee that the
contracts are defect-free.

Users, integrators and independent security researchers should review
the verified source code, assumptions, findings and unresolved review
items before relying on the protocol.
