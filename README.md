# Building a secure self-service export layer for Wazuh

A security engineering case study on extracting large log datasets from Wazuh / OpenSearch without giving users a general-purpose shell or distributing backend credentials.

**Scope:** Python · PowerShell · Linux · OpenSSH · OpenSearch · Wazuh  
**Project status:** Implemented and operationally tested in an internal environment. This repository documents the design, not the production implementation.

## Engineering ownership

My responsibilities covered the complete engineering lifecycle:

- Requirements analysis and architectural design
- Python and PowerShell implementation
- Security architecture and access control
- Data integrity and performance validation
- SIEM integration and detection engineering
- Operational deployment, documentation and maintenance

## The problem

A routine request from an administrator exposed a gap between interactive log exploration and bulk data extraction. The existing Discover workflow could retrieve small responses, but was not suitable for exporting millions of records for investigation or offline analysis.

A direct API script would solve the retrieval problem. It would not, by itself, solve delegated access, reproducibility, data integrity, resource contention, interrupted transfers or accountability.

The objective was to turn a saved search into a reliable, auditable export operation while keeping the existing SIEM and its access controls in place.

## Architecture

![Logical architecture: Windows client, restricted SSH transport, gateway, backend APIs, export pipeline and audit](diagrams/architecture.svg)

The user supplies a saved search reference and a time interval. A restricted SSH session invokes a server-side Python gateway. The gateway authorizes the operation and retrieves the saved query and data-view metadata. An export engine reads matching documents in batches, produces CSV parts, performs global offline time sorting and packages the results into a standard ZIP archive.

A lightweight PowerShell client receives the archive, checks the manifest and file hashes, and exposes the final output only after validation. The export operation itself is monitored by Wazuh.

## Design decisions

| Problem | Decision |
|---|---|
| Reproducing a search | Resolve the persisted Saved Search and its referenced data view; require an explicit time interval. Reject unsupported query semantics instead of silently approximating them. |
| Large datasets | Batched scroll retrieval, segmented CSV output and external time sorting rather than loading the entire result into memory. |
| Delegated access | Per-user SSH and backend identities, a forced server-side command and separate application-level authorization. |
| Protecting the SIEM | Bound export size and duration, serialize export jobs, isolate temporary storage and reject requests outside configured limits. |
| Interrupted jobs | Supervise the worker, terminate it on disconnect, release the shared lock and clean up temporary files. Recover abandoned jobs periodically. |
| Data integrity | Compare counts, detect shard failures, verify packaged file hashes and independently validate row preservation during development. |
| Accountability | Correlate authentication, export lifecycle events and sensitive configuration access using the existing SIEM. |

## Measured results

| Metric | Representative large export |
|---|---:|
| Exported records | ~7.76 million |
| Retrieval time | ~11 min 42 s |
| Average retrieval rate | ~11,000 records/s |
| Global offline sorting | ~4 min 28 s |
| ZIP packaging | ~21 s |
| Combined processing phases | ~16 min 32 s |
| CSV parts | 16 |
| Independent row-multiset validation | Passed |

These are rounded observations from a historical workload, not a capacity guarantee or a performance comparison with other SIEM platforms. The combined time excludes independent validation and network delivery. See [benchmark methodology](benchmarks.md).

## What was validated

- Supported saved-search semantics and representative agreement with Discover counts.
- Large and empty exports, selected columns and complete JSON records.
- Independent preservation of row contents across offline sorting.
- Representative negative tests for SSH access, gateway authorization and backend read/write permissions.
- Cancellation, lock release, periodic cleanup and the ingestion of structured audit events.

The release validation record reports 111 passing local regression tests after a test-harness correction. Local tests and operational checks are different evidence classes; neither constitutes a penetration test or exhaustive security certification.

## Engineering lessons

The most important result was not the CSV exporter itself. It was the set of boundaries around it: a narrowly scoped interface, independent authorization layers, bounded work, an explicit data contract and observable failure handling.

A particularly useful integration lesson was that a JSON event can pass decoder and rule tests but still fail indexing because of an incompatible field mapping. Validation must extend to the actual indexed document.

## Further reading

- [Architecture and data contract](docs/architecture.md)
- [Security design and trust boundaries](docs/security-design.md)
- [Lessons learned](docs/lessons-learned.md)
- [Benchmark methodology and limitations](benchmarks.md)



## Repository scope

This is an independently authored description of an internal engineering project. Production source code, configurations, credentials, operational logs and organization-specific identifiers are not included. It is not a downloadable exporter or an official Wazuh project.
