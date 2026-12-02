# MIVC architecture and service boundaries

## 1. Platform model

Metadusk Identity & Verification Center (MIVC) is a platform domain composed of independently maintained services. The MIVC parent repository coordinates cross-service architecture and contracts; it is not a monolithic runtime and is not required by an installed service at runtime.

## 2. Initial service: Metadusk Identity

Repository: https://github.com/Iamgetty/metadusk-identity

Metadusk Identity is the first service under MIVC. It provides the Identity Center (DII) capability and owns its implementation, tests, versioning, and release lifecycle.

Review implementation against two distinct operating contexts:

1. **Metadusk-operated authority:** central first-party identity services may use durable infrastructure where required for account, session, recovery, revocation, and protocol state.
2. **Customer/client-installed mode:** installation and operation must not impose a database, Redis, or local persistence requirement. It must not silently retain customer identities, credentials, sessions, or tokens. If a requested capability requires durable state, it must use a customer-selected or remote authoritative service, or be explicitly unavailable in stateless mode.

These contexts must not be conflated in configuration, documentation, tests, or release claims.

## 3. MIVC capability domains

The platform capability map includes:

- Identity Center (DII)
- Trust Services
- Digital Credential Services
- Digital Signature and Trust Transactions
- Identity Governance and Administration
- Privacy and Consent Services
- Identity Intelligence Services

These are domain boundaries, not an automatic instruction to create seven repositories. Create a separate service repository only when a capability has a genuinely independent installation, release, security, operational, or ownership boundary. Otherwise, keep it as a well-defined module within its owning service.

## 4. Cross-service contracts

Before services integrate, define and version explicit contracts for:

- identity and subject identifiers;
- authentication and assurance context;
- credential formats and lifecycle;
- verification outcomes and evidence references;
- consent and privacy decisions;
- signing requests and verification results;
- audit event shape and correlation identifiers;
- error semantics, version compatibility, and deprecation.

Do not share private keys, password material, session secrets, or other sensitive state through shared packages or cross-service contracts.

## 5. Security and state rules

- Use least-privilege service identities and scoped credentials.
- Validate inputs at trust boundaries.
- Keep secrets out of source control, logs, and client bundles.
- Use cryptographic algorithms and key handling appropriate to the security purpose.
- Make provider integrations replaceable and test failure paths.
- Treat security-critical dependency failures as unavailable; do not silently downgrade.
- Do not claim durability for in-memory state.
- Define data ownership, retention, deletion, and revocation semantics for every stateful capability.

## 6. Delivery rules

- Develop service implementation in its service repository.
- Use feature branches and pull requests for subsequent changes.
- Run relevant unit, integration, security, and compatibility tests before merge.
- Do not merge or deploy without explicit approval.
- Mark planned, partial, disabled, staging-only, and production-ready capabilities accurately.
