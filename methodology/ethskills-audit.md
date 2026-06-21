# ETHSKILLS audit methodology

Audit system:

- ETHSKILLS Audit skill
- https://ethskills.com/audit/SKILL.md

ETHSKILLS describes its audit workflow as a deep EVM smart-contract
audit system covering more than 500 checklist items across 19 security
domains.

Its methodology uses specialist-agent analysis to review areas such as:

- lending and collateral accounting;
- token behavior;
- access control;
- reentrancy;
- rounding and precision;
- proxies and upgradeability;
- signatures;
- oracles;
- governance;
- bridges;
- protocol-specific economic invariants.

For OpLend V2.2, the AI-assisted review was combined with executable
Foundry tests, fuzzing, stateful invariants, Slither static analysis and
deployed-runtime correspondence checks.

Audit observations were not treated as confirmed solely because an
agent reported them. Findings were compared against the exact V2.2
source and, where possible, tested through dedicated executable
regression cases.

This methodology does not represent certification by a traditional
human audit firm.
