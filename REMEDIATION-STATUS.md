# Remediation Status

| Area | V2.2 status |
|---|---|
| Predictable-address prefunding | Isolated from economic accounting and regression-tested |
| Unsolicited donations | Do not create additional protocol claims |
| Borrower repayment | Full repayment required |
| Settlement | Binary tracked USDC-or-collateral pools |
| Partial-fill pricing | Cumulative accounting implemented |
| Collateral admission | Strict allowlist enforced |
| Inbound transfers | Exact balance-delta validation |
| Outbound claims | Atomic transfer validation and retryable claims |
| Reentrancy | Dedicated callback regression coverage |
| Unsold collateral | Pull-based borrower refund claim |
| Compiler profile | Solidity 0.8.24, optimizer 200, Via IR |

Material future fixes require a new deployment because V2.2 is immutable.
