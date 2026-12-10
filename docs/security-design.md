# Security design and trust boundaries

[Back to overview](../README.md)

![Layered authorization model](../diagrams/authorization-flow.svg)

## Design objective

Provide a specific export capability, not a general shell, an unrestricted query API or a privileged service account shared by every administrator. Treat the client as an untrusted request origin; meaningful authorization and limits are enforced on the server.

| Layer | Responsibility |
|---|---|
| SSH transport | Individual public-key authentication, host identity verification, restricted connection origin, forced command and disabled interactive/forwarding capabilities. |
| Gateway | Validate the narrow request interface, enforce identity and server-owned policy, authorize the requested search/data scope and apply execution limits. |
| Backend | Use distinct read-oriented backend identities and TLS-verified API connections. Backend permissions remain authoritative for data access. |
| Execution | Run with an unprivileged identity, isolate working directories and protect service configuration from modification by export users. |
| Monitoring | Record authentication, request lifecycle and access to sensitive configuration through the existing logging and SIEM pipeline. |

These controls are complementary. Authentication is not authorization. A saved search selects data but is not a security boundary equivalent to document- or field-level security. Likewise, a successful export is not proof that the account has no excess privileges.

## Identity lifecycle

Each administrator has an individual SSH key and an individual backend account. The private key and its passphrase remain with the administrator; backend credentials stay on the service host. A role definition can be shared where data entitlements are identical without sharing credentials.

Onboarding provisions an initially disabled policy, then verifies effective permissions and activates the account. Revocation removes access at the gateway and SSH layers. An already running job must be handled separately. Full account removal and rotation of backend secrets belong to the offboarding process.

## Protecting service availability

The gateway restricts request scope, document count, execution duration and concurrency. An isolated, bounded spool protects the main filesystem from unbounded export files. A minimum free-space check is an admission condition, not a guarantee of sufficient capacity for every possible result.

Document counts do not directly bound bytes, query cost or indexer IO. The service reduces risk but does not guarantee that bulk searches have no impact on the SIEM. Resource limits should be selected using local workload and capacity measurements.

## Audit and detection

Structured audit events distinguish request initiation, output preparation, completed server streaming, authorization denial, technical failure and cancellation. Correlation identifiers connect lifecycle events and the delivered manifest. Authentication evidence and filesystem auditing provide additional context.

The SIEM classifies routine activity separately from security-relevant denials and operational failures. Not every rejected request is an incident. A server-side streaming completion also does not prove that the client successfully validated and retained the archive.

## Validation and residual assumptions

Operational tests included representative denied shell/forwarding operations, rejected gateway scopes, allowed backend reads, denied backend writes, denied reads outside the authorized scope and policy deactivation and SSH key revocation. These checks are evidence for the tested operations, not exhaustive coverage of every API or tenant configuration.

The current design depends on a trusted service host, protected configuration and an approved access environment. Host compromise, malicious authorized exports, secret exposure under a compromised identity and tampering with unsigned artifacts remain relevant risks. File permissions are not a secrets vault, and structured audit is not a tamper-proof ledger.

The full disaster-recovery path, every abnormal client termination mode and all negative network-origin scenarios were not operationally demonstrated. The design is not presented as an independently audited security product.
