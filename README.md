# Metadusk Identity & Verification Center (MIVC)

MIVC is the parent platform and engineering domain for Metadusk's identity, verification, credential, trust, and identity-governance capabilities.

This repository coordinates cross-service architecture, contracts, service boundaries, integration standards, and release alignment. It is not a monolithic runtime and is not a dependency required by the individual services at runtime.

## Service structure

| Service or capability | Responsibility | Repository/status |
|---|---|---|
| **Metadusk Identity** | Identity Center (DII): identity authority, accounts, authentication integration, sessions, and identity lifecycle | [Iamgetty/metadusk-identity](https://github.com/Iamgetty/metadusk-identity) — existing implementation repository |
| **Metadusk Trust Services** | Trust and verification capabilities | Planned; repository not created |
| **Digital Credential Services** | Issuance, presentation, and verification of digital credentials | Planned capability domain |
| **Digital Signature and Trust Transactions** | Digital signatures and trust transaction capabilities | Planned capability domain |
| **Identity Governance and Administration** | Identity lifecycle governance and access administration | Planned capability domain |
| **Privacy and Consent Services** | Consent, privacy preferences, and related controls | Planned capability domain |
| **Identity Intelligence Services** | Identity-related intelligence and risk signals | Planned capability domain |

This is a capability map, not a claim that every capability has a separate repository or is production-ready. Capabilities may remain modules within an existing service until independent release and operational ownership justify a separate repository.

## Architecture principles

- **API-first and headless:** capabilities are exposed through documented APIs and integration contracts, not tied to a particular user interface.
- **Provider-neutral:** external identity, verification, messaging, and infrastructure providers are integrated through replaceable adapters.
- **Independent installation:** a client-installed component must not require a database, Redis, or another persistence service merely to install or start.
- **No hidden customer data store:** client-installed components must not silently persist customer identities, credentials, sessions, or tokens locally.
- **Explicit state ownership:** capabilities requiring durable state must use an explicitly selected authoritative store or remote authority. Durable sessions, recovery, revocation, and OAuth/OIDC state must never be represented as durable by process memory.
- **Independent service lifecycle:** each service owns its implementation, tests, versioning, release process, and deployment boundary.
- **Secure by default:** least privilege, strong cryptography, auditable security decisions, data minimisation, and fail-closed handling for security-critical dependencies.

## Current implementation focus

The first implementation focus is **Metadusk Identity**, maintained in [Iamgetty/metadusk-identity](https://github.com/Iamgetty/metadusk-identity).

Its centrally operated Metadusk identity authority may use durable infrastructure appropriate to that operated service. This is distinct from the no-database, stateless requirement for client-installed deployments.

## Delivery status

A capability listed as planned is not necessarily implemented, operationally enabled, independently released, or production-ready. No production deployment is performed by work in this repository unless separately approved.

See:
- [MIVC architecture and service boundaries](architecture/mivc-architecture-and-service-boundaries.md)
- [Service and capability register](governance/service-capability-register.md)
