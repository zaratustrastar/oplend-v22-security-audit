# Findings status

> **Static-analysis clarification:** The historical filtered Slither run reported 0 results, while a fresh unrestricted Slither 0.11.5 run reported 57 detector results. Both outputs are preserved; see `STATIC-ANALYSIS.md`.


## Audit source

The security review was performed using the ETHSKILLS Audit skill and
then validated against the exact deployed V2.2 source through Foundry
regression tests, fuzz tests, stateful invariants, Slither analysis and
deployed-bytecode correspondence checks.

Agent-reported observations were not treated as confirmed findings
without source-level or executable evidence.

## Consolidated status

| Topic | Current status | Evidence or next step |
|---|---|---|
| Predictable future-vault prefunding | Mitigated in deployed V2.2 | Exact runtime match and dedicated regression tests |
| Collateral donations | Tested: no additional claims | Prefunding, binary-settlement and invariant tests |
| USDC donations | Tested: no additional claims | Binary-settlement and invariant tests |
| Full repayment | Enforced | Full-repayment regression suite |
| Partial-fill pricing | Cumulative pricing implemented | Cumulative-pricing regression suite |
| Strict collateral allowlist | Enforced | Strict-allowlist regression suite |
| Exact collateral transfers | Enforced | Adversarial and manual-review regression suites |
| Exact marketplace USDC payouts | Enforced | Manual-review regression suites |
| Reentrancy callbacks | Rejected atomically | Dedicated reentrancy regression suite |
| Borrower USDC blacklist | Operational dependency | Review permissionless third-party repayment |
| Seller USDC blacklist | Funding availability dependency | Review escrow and payout design |
| Zero-output P redemption | Open boundary review | Add reachable-state rounding proof |
| Minimum P purchase | Open boundary review | Quantify realistic minimum order sizes |
| P donation to marketplace | Priority open review item | Test repayment and default settlement |
| Zero-P and zero-N terminal state | Open review item | Verify no accounted assets remain inaccessible |

## Interpretation rules

Raw token balances and protocol-accounted balances are intentionally
different.

A finding involving unsolicited assets must demonstrate a change to one
or more of:

- P or N token supply;
- marketplace inventory;
- tracked settlement pools;
- borrower credits;
- lender redemption claims.

A larger raw token balance alone is not evidence of an additional
economic claim.

External-token availability failures should be distinguished from:

- attacker-controlled theft;
- protocol insolvency;
- accounting dilution;
- permanent loss of tracked user claims.
