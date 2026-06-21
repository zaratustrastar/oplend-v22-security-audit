# Reproduction Commands

Run from the repository root.

## Prerequisites

- Foundry with Solidity 0.8.24 support
- Slither
- Python 3
- GNU sha256sum

## Format and build

    forge fmt --check src/PMFIOpLendingV22.sol test/*.sol
    forge clean
    forge build --sizes

## Complete V2.2 suite

    forge test --match-path 'test/PMFIOpLendingV22*.sol' -vv

Expected result: 71 tests passed, 0 failed, 0 skipped.

## Predictable-address prefunding regression

    forge test --match-contract PMFIOpLendingV22PrefundRegressionTest -vvv

Expected result: 3 tests passed, 0 failed, 0 skipped.

## Static analysis

    slither .

Expected result: 0 results.

## Verify evidence manifests

    sha256sum -c verification/source-and-test-hashes.sha256
    sha256sum -c verification/openzeppelin-hashes.sha256
    sha256sum -c MANIFEST.sha256
