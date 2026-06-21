# Dependency Provenance

## OpenZeppelin Contracts

The reviewed project used an ignored, vendored OpenZeppelin Contracts
snapshot.

- package metadata version: `5.0.2`
- reviewed source location: `lib/openzeppelin-contracts`
- independent dependency Git metadata: not present
- original upstream Git commit: not recoverable from the reviewed tree
- publication method: exact installed contracts tree, package metadata,
  license, and SHA-256 manifest

This repository deliberately does not claim an upstream commit that
cannot be proven.

## Compiler remappings

The complete reviewed remapping set is retained because Solidity records
compiler remappings in contract metadata.

Some entries point to dependency directories that were not preserved and
are not imported by the reviewed OpLend V2.2 source or tests. They remain
in `remappings.txt` solely to reproduce the exact reviewed bytecode
metadata.

## forge-std

The exact reviewed OpLend V2.2 source, `TestBase.sol`, and 14 V2.2 test
files contain no `forge-std/` imports.

The forge-std source directory was not preserved and is not published.
Its unused historical remapping is retained only as an exact compiler
input.

## Compiler profile

- Solidity 0.8.24
- optimizer enabled
- optimizer runs: 200
- Via IR enabled
- EVM version: Cancun
- bytecode metadata hash: IPFS
- fuzz runs: 1000
- invariant runs: 256
- invariant depth: 50
