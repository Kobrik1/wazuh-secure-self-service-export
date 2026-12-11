# Building a secure self-service export layer for Wazuh

A security engineering case study on replacing repetitive, manual Wazuh / OpenSearch export requests with a controlled self-service workflow for large investigative datasets, without distributing backend credentials or granting general-purpose shell access.

**Scope:** Python · PowerShell · Linux · OpenSSH · OpenSearch · Wazuh  
**Project status:** Implemented and operationally tested in an internal environment. This repository documents the design, not the production implementation.

## The problem

In the Wazuh / OpenSearch deployment where this project originated, native Discover and reporting workflows were not reliable enough for large exports from persisted Saved Searches. A recurring administrative request was to retrieve complete datasets for offline analysis, sometimes involving millions of log records. Another practical problem was that generated CSV reports could omit the time field even though Discover displayed it — a significant limitation for security investigations and timeline reconstruction.

The existing workaround was to manually translate each request into an OpenSearch query, prepare or adapt an external export script, execute it and deliver the results. This worked, but every new request required intervention from the SIEM administrator. Changes to filters, columns or time ranges could mean repeating the same work.

The objective was therefore not another one-off CSV exporter, but a reusable self-service capability: an authorized administrator saves a search in Discover, supplies its reference and a time interval, and receives a validated ZIP containing the selected data. No manual OpenSearch query construction, dedicated script or SIEM administrator intervention is required for each supported export.

### Background and upstream context

Similar reporting challenges have been documented upstream:

- [Wazuh #37294 – CSV row limit configuration](https://github.com/wazuh/wazuh/issues/37294): a historical report of Discover CSV exports remaining capped at 10,000 rows despite a higher configured limit.
- [OpenSearch dashboards-reporting #335 – Missing Time field in CSV reports](https://github.com/opensearch-project/dashboards-reporting/issues/335): omission of the implicit time column from generated reports.
- [Wazuh Dashboard #1434 – Configurable Discover CSV row limit](https://github.com/wazuh/wazuh-dashboard/issues/1434): upstream work to make CSV row limits configurable and consistent.

These references provide historical context, not an assessment of the current capabilities of any particular product version. Some limitations may already have been addressed or may be resolved in future releases. The project does not depend on these issues remaining open.

### Beyond a reporting workaround

Moving from individual scripts to a self-service service introduced requirements that go beyond increasing a reporting limit: reproducible search semantics, an explicit output contract, delegated access, data integrity, resource contention, interrupted transfers and accountability.

The service complements native reporting rather than replacing it. Its purpose is to retain direct control over how large investigative datasets are retrieved, processed, validated and delivered, independently of the native reporting implementation and its evolution. This does not imply compatibility with every Wazuh or OpenSearch release: the resolver and backend API integrations still require compatibility validation after upgrades.

## Architecture

![Logical architecture: Windows client, restricted SSH transport, gateway, backend APIs, export pipeline and audit](diagrams/architecture.svg)

The user supplies a saved search reference and a time interval. A restricted SSH session invokes a server-side Python gateway. The gateway authorizes the operation and retrieves the saved query and data-view metadata. An export engine reads matching documents in batches, produces CSV parts, applies global offline time sorting when requested and packages the results into a standard ZIP archive.

A lightweight PowerShell client receives the archive, checks the manifest and file hashes, and exposes the final output only after validation. The export operation itself is monitored by Wazuh.

## Design decisions

| Problem | Decision |
|---|---|
| Reproducing a search | Resolve the persisted Saved Search and its referenced data view; require an explicit time interval. Reject unsupported query semantics instead of silently approximating them. |
| Time field and output contract | Automatically include the time field configured in the data view as the first CSV column, even when it is absent from the saved column list. Preserve the remaining selected columns and support full JSON records in a single CSV cell. |
| Large datasets | Batched scroll retrieval, segmented CSV output and external time sorting rather than loading the entire result into memory. |
| Delegated access | Per-user SSH and backend identities, a forced server-side command and separate application-level authorization. |
| Protecting the SIEM | Enforce document-count and duration limits, serialize export jobs, isolate temporary storage and reject requests outside configured limits. |
| Interrupted jobs | Supervise the worker, terminate it on disconnect, release the shared lock and clean up temporary files. Recover abandoned jobs periodically. |
| Data integrity | Compare counts, detect shard failures, verify packaged file hashes and independently validate row preservation during development. |
| Accountability | Record authentication, export lifecycle events and sensitive configuration access in the existing SIEM, with identifiers for correlation. |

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
| Independent pre-sort/post-sort row-multiset validation | Passed |

These are rounded observations from a historical workload, not a capacity guarantee or a performance comparison with other SIEM platforms. The combined time excludes independent validation and network delivery. See [benchmark methodology](benchmarks.md). Independent validation confirmed preservation of row contents and duplicate multiplicity across sorting, not independent retrieval of every source document.

## What was validated

- Supported saved-search semantics and representative agreement with Discover counts.
- Large and empty exports, automatic time-field inclusion, selected columns and complete JSON records.
- Independent preservation of row contents across offline sorting.
- Representative negative tests for SSH access, gateway authorization and backend read/write permissions.
- Cancellation, lock release, periodic cleanup and the ingestion of structured audit events.

The release validation record reports 111 passing local regression tests after a test-harness correction. Local tests and operational checks are different evidence classes; neither constitutes a penetration test or exhaustive security certification.

## Engineering lessons

The practical result is that supported export requests no longer require a new script or manual query from the SIEM administrator. The engineering value lies in making this capability reusable without relaxing authorization, losing data fidelity or ignoring operational failure modes.

A particularly useful integration lesson was that a JSON event can pass decoder and rule tests but still fail indexing because of an incompatible field mapping. Validation must extend to the actual indexed document.

## AI-assisted engineering

This project was developed with substantial AI assistance in exploring designs, writing and reviewing code, debugging and preparing documentation. I defined the requirements, challenged proposed solutions, made engineering decisions and performed operational testing in the internal environment. The iterative process was both useful and genuinely enjoyable.

## Further reading

- [Architecture and data contract](docs/architecture.md)
- [Security design and trust boundaries](docs/security-design.md)
- [Lessons learned](docs/lessons-learned.md)
- [Benchmark methodology and limitations](benchmarks.md)

## Repository scope

This is an anonymized technical case study of an internal engineering project. Production source code, configurations, credentials, operational logs and organization-specific identifiers are not included. It is not a downloadable exporter or an official Wazuh project.
