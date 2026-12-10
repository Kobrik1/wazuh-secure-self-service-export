# Architecture and data contract

[Back to overview](../README.md)

## From interactive search to a reproducible export

The input is a reference to a persisted Saved Search plus an explicit time interval. A Discover URL can be used as a convenient reference, but transient UI state is not treated as persisted configuration. This distinction prevents a user from assuming that an unsaved filter or a temporary column selection was exported.

The resolver retrieves the saved object and its primary referenced data view. It preserves supported query expressions, graphical filters (including negations), selected columns and source exclusions. Nonempty queries in unsupported languages are rejected. The implemented path supports Lucene and supported graphical filters, not arbitrary Discover query semantics.

## Processing pipeline

| Stage | Responsibility | Failure handling |
|---|---|---|
| Resolve | Build an explicit export plan from the persisted search and requested interval. | Reject ambiguous or unsupported inputs. |
| Authorize | Check the server-side policy and the backend identity. | Reject before bulk data extraction. |
| Retrieve | Use a precise count and batched scroll retrieval. | Check shard status and consistency with the scroll snapshot; do not silently deliver an incomplete dataset. |
| Serialize | Produce bounded-size CSV parts with explicit column order. | Preserve source values and keep complete JSON records in a single cell where requested. |
| Sort | Apply global offline time ordering across all output parts. | Do not confuse per-part ordering with global ordering. |
| Package | Produce a standard ZIP with CSV files and a manifest. | Check file counts, lengths, hashes and archive consistency. |
| Deliver | Stream the archive over SSH; keep progress separate from the data stream. | The client validates the archive before exposing the final filename. |

The retrieval order is optimized for reading rather than presentation. Sorting is performed after extraction, using disk-backed processing. This avoids requiring a single large in-memory data structure or asking the search backend to perform the final global presentation sort. It trades additional temporary storage and processing time for bounded working sets and explicit control over output ordering. Peak memory and disk usage were not formally benchmarked.

## Output contract

CSV columns follow the persisted selection, with the time field included. Full JSON records can be preserved as JSON in one CSV cell; arbitrary flattening is not performed. CSV parts are delivered as ordinary files within a ZIP rather than requiring users to unpack nested compressed files.

The distribution manifest carries technical metadata needed for validation, including file names, row counts, lengths, checksums and a correlation token. Internal query details and backend secrets are not required by the recipient. The exported data itself can still contain sensitive information and must be handled under the organization's data-handling rules. Preserving original CSV values also means spreadsheet software must treat untrusted values as data rather than formulas.

## Integrity is more than a successful download

There are three separate questions:

1. Did the export retrieve the expected snapshot without reported shard failures or count inconsistencies?
2. Did sorting preserve the complete multiset of row contents, including duplicates?
3. Did the client receive the exact packaged bytes and expected file set?

Count checks, a disk-backed independent row-digest validator and client-side manifest verification address these questions at different stages. The independent validator checks the pre-sort and post-sort exports during development/acceptance; it is not run for every request and does not independently prove source completeness. SHA-256 file checks are consistency controls, not signatures or proof of authenticity against a compromised producer.

## Failure and recovery model

A supervisor owns the job lifecycle and a shared export lock. The worker performs the data extraction. On client disconnect the supervisor terminates the worker, waits for it, cleans temporary files and releases the lock. Periodic cleanup handles abandoned work left by abnormal termination without interfering with an active job.

The service deliberately avoids a distributed queue and additional web application. A bounded, single-job execution model was appropriate for the initial administrative workload. This is a trade-off: a busy service rejects new export requests rather than promising immediate execution.
