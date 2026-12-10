# Lessons learned

[Back to overview](../README.md)

## 1. Exporting data is easy; reproducing a search is harder

A raw query does not capture every aspect of a persisted Discover search. Referenced data views, negated filters, time boundaries, column selections and source exclusions matter. The exporter must define what it supports and explicitly reject unsupported semantics. Silently broadening an investigation dataset is worse than failing the request.

## 2. Sorting and integrity are separate problems

Reading efficiently and presenting a globally ordered result are different workloads. External sorting makes it possible to separate them, but it introduces another stage where rows can be dropped, duplicated or changed. Comparing row counts alone is insufficient. A duplicate-aware multiset check over row digests detects changes that a simple count would miss.

## 3. Least privilege requires negative testing

A successful read proves that an identity can read, not that it cannot write. Effective role mappings must be inspected, including inherited/default permissions. Test representative forbidden actions using a disposable test index rather than modifying real log data. Validate the application policy separately from the backend role: the two controls should remain independently effective.

## 4. Disconnect handling is part of the service contract

A client can disappear while a remote worker continues running. Merely closing the client process is not sufficient recovery. The worker lifecycle, ownership of locks and temporary storage need an explicit design. Test actual disconnects and confirm that another export can start afterwards.

## 5. A decoder test is not an ingestion test

In one integration iteration, a structured audit payload decoded correctly and matched its detection rules. It still failed indexing because a scalar field conflicted with an existing object mapping. A technology-specific field name resolved the collision without changing the existing mapping.

The lesson is general: inspect existing field types before adding custom JSON fields, avoid generic names that may overlap with established schemas and verify the full path from log generation to the indexed document. The same discipline applies to rule hierarchy: inspect effective matching, not just syntax.

## 6. Keep the release maintainable

Separate the retrieval engine, gateway, packaging, client and provisioning components. That separation allowed audit and transport fixes without unnecessarily changing the validated data-processing code. Use versioned artifacts, regression tests and an operational runbook; document untested scenarios rather than relabeling them as successes.
