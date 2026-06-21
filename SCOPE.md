# Scope

## Reviewed contracts

- PMFILegTokenV22
- PMFIPositionVaultV22
- PMFIPositionFactoryV22
- PMFIPrimaryMarketplaceV22

## Reviewed deployment

- Base Mainnet, chain ID 8453
- Factory: 0xb2458426F7263B3Aec44ba6E3466bB4B5A175ccf
- Primary marketplace: 0xcC3E1C18b58eE8Ec6550C60b75d820E4b45e2D2F
- Base USDC: 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913
- Administrative Safe: 0x7C8d9ad4F51299b02755Ec13C018004008b45494
- Source commit: 37c5ce52e2714222c25f94d75c31522755cc6827
- Source SHA-256: c79797d82e6a294a690393b5512012989bd053e6d1b7c16b8ca5c1e5b233f79c

## In scope

Position creation, collateral accounting, P/N token supply, primary funding, partial fills, cumulative pricing, repayment, settlement, refunds, allowlisting, pauses, deadlines, token-transfer behavior, reentrancy, fuzzing, stateful invariants, static analysis, and deployed-runtime correspondence.

## Out of scope

Frontend code, wallet authentication, website infrastructure, Safe signer security, Circle's internal controls, token-price estimates, future protocol versions, future collateral integrations, and offchain operational processes.
