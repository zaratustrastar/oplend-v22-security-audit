# Deployment correspondence

## Network

Base Mainnet, chain ID 8453.

## Contracts

Factory:

0xb2458426F7263B3Aec44ba6E3466bB4B5A175ccf

Marketplace:

0xcC3E1C18b58eE8Ec6550C60b75d820E4b45e2D2F

Base USDC:

0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913

Owner and fee-recipient Safe:

0x7C8d9ad4F51299b02755Ec13C018004008b45494

## Source revision

Deployed V2.2 commit:

37c5ce52e2714222c25f94d75c31522755cc6827

PMFIOpLendingV22.sol SHA-256:

c79797d82e6a294a690393b5512012989bd053e6d1b7c16b8ca5c1e5b233f79c

## Compiler profile

- Solidity 0.8.24
- Optimizer enabled
- Optimizer runs: 200
- Via IR enabled

## Runtime comparison

The local and deployed factory runtimes both contain 21,839 bytes.

The compiled artifact contains eight immutable locations covering
256 bytes. After replacing local immutable placeholders with the
deployed values, the local artifact matches the onchain runtime exactly.

See verification/deployed-bytecode-match.log.
