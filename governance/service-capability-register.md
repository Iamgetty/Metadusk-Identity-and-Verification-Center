# MIVC service and capability register

This register tracks the platform structure. Entries marked planned are not implementation or availability claims.

| Domain | Current disposition | Implementation location |
|---|---|---|
| Identity Center (DII) | Existing implementation work; verify each capability against its PR and release gates | [Metadusk Identity](https://github.com/Iamgetty/metadusk-identity) |
| Trust Services | Planned | To be determined |
| Digital Credential Services | Planned capability domain | To be determined |
| Digital Signature and Trust Transactions | Planned capability domain | To be determined |
| Identity Governance and Administration | Planned capability domain | To be determined |
| Privacy and Consent Services | Planned capability domain | To be determined |
| Identity Intelligence Services | Planned capability domain | To be determined |

## Repository decision rule

Create a separate repository only when a capability needs an independent installation or release lifecycle, a distinct security boundary, separate operational ownership, or a separately consumable product interface.

Until then, keep related capabilities within the owning service repository as modules with clear internal boundaries. Do not create empty repositories simply to mirror every row in this register.

## Status vocabulary

- **Planned:** agreed future capability; implementation may not have started.
- **In development:** code exists on a working branch or pull request.
- **Implemented:** code and relevant tests exist; this does not imply operational readiness.
- **Staging verified:** exercised in a controlled staging environment with recorded evidence.
- **Operationally enabled:** required dependencies, controls, monitoring, and release gates are satisfied.
- **Production ready:** release approval and production-readiness evidence are complete.
- **Disabled:** deliberately unavailable; do not present as an active service.

Update this register only from verifiable repository and release evidence.
