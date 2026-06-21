# Predictable-address prefunding

A future CREATE vault address can be predicted and can receive tokens
before deployment.

The required V2.2 invariant is that unsolicited prefunding must not:

- block legitimate creation;
- increase accounted collateral;
- mint additional P or N tokens;
- increase marketplace inventory;
- increase borrower refunds;
- increase lender recovery.

The dedicated regression suite predicts and prefunds the future vault,
creates the legitimate position, and verifies that raw balances include
the donation while accounted claims do not.

Fresh output:

../test-results/prefund-regression.log

Deployment correspondence:

../verification/deployed-bytecode-match.log

Current disposition:

Mitigated and regression-tested in deployed V2.2.
