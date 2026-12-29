# OmniBurn evidence

## Completed

- Confirmed plain-language design card and authority model
- Isolated local Git repository and builder scaffold
- Repository-aware deterministic preflight using Programmable Builder schema 1.3.0
- Official deBridge documentation check for Ethereum and Base DLN deployments
- Read-only Base RPC runtime hashes for the documented DLN destination and external-call adapter proxies
- Worked fee, conservation, rounding and failure examples in the proposal

The historical schema 1.3.0 report records `REDESIGN_REQUIRED` for the Ethereum-source/Base-destination mismatch. This is a structural diagnostic, not a statement that it is the only blocker. Executable contracts, fee accounting, launch tooling, proxy implementation/admin bindings and the planned test evidence are also missing. The stored report has not been rerun or promoted under the newer platform standard.

The proposal repository and original draft application PR #62 were published; that original package binds commit `32b93d6600bbafdea5d3fd0ca04d9a9c17268a5e`. This documentation correction does not update that immutable binding or complete prototype review.

## Not completed or claimed

- Solidity source or generated hook address
- Unit, fork, fuzz or invariant tests
- Static analysis
- Independent security, bridge or economic review
- A replacement source-bound application package under the current intake contract
- Deployment, source verification, live fee collection or burn execution
- Routing, Hooklist, indexing, provider or platform availability

## External references

- Programmable repository and Builder documentation: `https://github.com/0xprogrammable/programmable`
- deBridge deployed contracts: `https://docs.debridge.com/dln-details/overview/deployed-contracts`
- deBridge Hooks trust and execution model: `https://docs.debridge.com/dln-details/overview/deBridge-hooks`
- Pinned deBridge source revision: `d54e94f2b5102bff89a4df506404bb77f3edc148`
- Base proxy runtime hash observed for `0xE7351Fd770A37282b91D153Ee690B63579D6dd7f` and `0x61eF2e01E603aEB5Cd96F9eC9AE76cc6A68f6cF9`: `0x6bec2bf64f7e824109f6ed55f77dd7665801d6195e461666ad6a5342a9f6daf5`

## Intake availability checked 29 December 2026

GitHub reports `programmablehq/PROGRAMMABLE` as archived and read-only. A follow-up comment to PR #62 was rejected with HTTP 403 for that reason. The `0xprogrammable/submit-launch` destination referenced by current platform documentation redirects to `programmablehq/Launch-Policy`, which GitHub also reports as archived. Neither endpoint currently provides a writable continuation for this application. No replacement submission or comment has been published there.

The documentation correction is published in this source repository; the central PR continues to bind the older source revision. A writable, maintainer-designated intake contract and the outbound-chain architecture decision are required before preparing a replacement application. These external blockers do not complete the missing applicant implementation or tests.
