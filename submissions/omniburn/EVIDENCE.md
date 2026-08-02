# OmniBurn evidence

## Completed

- Confirmed plain-language design card and authority model
- Isolated local Git repository and builder scaffold
- Repository-aware deterministic preflight using Programmable Builder schema 1.3.0
- Official deBridge documentation check for Ethereum and Base DLN deployments
- Read-only Base RPC runtime hashes for the documented DLN destination and external-call adapter proxies
- Worked fee, conservation, rounding and failure examples in the proposal

The current deterministic result is `REDESIGN_REQUIRED` solely because the launch target is Ethereum while the reference burn destination is Base. The report is stored in `compatibility-report.json` and preserves that real direction.

## Not completed or claimed

- Solidity source or generated hook address
- Unit, fork, fuzz or invariant tests
- Static analysis
- Independent security, bridge or economic review
- Public repository binding, push or application PR
- Deployment, source verification, live fee collection or burn execution
- Routing, Hooklist, indexing, provider or platform availability

## External references

- Programmable repository and Builder documentation: `https://github.com/0xprogrammable/programmable`
- deBridge deployed contracts: `https://docs.debridge.com/dln-details/overview/deployed-contracts`
- deBridge Hooks trust and execution model: `https://docs.debridge.com/dln-details/overview/deBridge-hooks`
- Pinned deBridge source revision: `d54e94f2b5102bff89a4df506404bb77f3edc148`
- Base proxy runtime hash observed for `0xE7351Fd770A37282b91D153Ee690B63579D6dd7f` and `0x61eF2e01E603aEB5Cd96F9eC9AE76cc6A68f6cF9`: `0x6bec2bf64f7e824109f6ed55f77dd7665801d6195e461666ad6a5342a9f6daf5`
