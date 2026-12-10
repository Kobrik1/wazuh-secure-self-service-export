# Benchmark methodology

[Back to overview](README.md)

These rounded figures summarize historical engineering acceptance measurements for specific internal log datasets. The source datasets and operational logs are not included. They are illustrative observations rather than reproducible public benchmarks or guaranteed service levels.

| Dataset (anonymized) | Records | Retrieval | Offline sort | Independent validation |
|---|---:|---:|---:|---:|
| Small, selected columns | ~11.4k | ~0.8 s | ~0.3 s | ~0.4 s |
| Medium, full JSON records | ~157k | ~46.6 s | ~19.1 s | ~15.7 s |
| Large log dataset | ~7.76M | ~702 s | ~268 s | Passed |

For the large dataset, packaging took approximately 21 seconds. The combined retrieval, sorting and packaging time was about 992 seconds (16 minutes 32 seconds), excluding independent validation and network delivery. The output was segmented into 16 CSV files.

### What was validated

The independent validator compared the pre-sort and post-sort exports using a disk-backed multiset of SHA-256 row digests, including multiplicity. It also checked global temporal ordering and the output contract. This establishes preservation between the two export stages, not independent retrieval of all source documents from the backend.

### What the figures do not establish

- Peak memory, CPU or disk consumption, or worst-case resource use.
- Performance under concurrent query workloads or on other hardware.
- A universal compression ratio or export-rate guarantee.
- A comparison with native reporting or other vendors' products.
- A full end-to-end remote transfer benchmark.

Actual rates vary with record structure, selected fields, backend load, storage and data distribution. The large dataset is intentionally described only by its approximate size and processing phases; source identities, time windows and environment topology are omitted.
