# OmniBurn

OmniBurn is a proposal for a configurable Programmable Uniswap v4 launch hook. A creator chooses an inclusive 1%–10% canonical-pool fee, while the fixed 0.10% Programmable allocation is included in that total. The remaining project share funds typed cross-chain token buybacks and verifiable burns through reviewed destination adapters.

The executor is creator-controlled and non-custodial: it may trigger a bounded batch manually or through a self-hosted worker, but it never receives fee principal. Trading remains independent of bridge or destination-chain failures.

This repository contains an architecture proposal only. It does not contain production contracts and makes no deployment, audit, acceptance, routing, or availability claim.

- Project: https://blackbullv4.fun
- Contact: https://x.com/Blackbull_v4
- Proposal: [`submissions/omniburn/PROPOSAL.md`](submissions/omniburn/PROPOSAL.md)
- Deterministic report: [`submissions/omniburn/compatibility-report.json`](submissions/omniburn/compatibility-report.json)

## License

MIT. Third-party dependencies remain subject to their own licenses.
