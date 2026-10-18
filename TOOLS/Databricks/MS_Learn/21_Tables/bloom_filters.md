---
id: "TOOLS/Databricks/MS_Learn/21_Tables/bloom_filters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/bloom-filters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bloom filter indexes (deprecated)

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/bloom-filters)

<!-- explainer:start -->
> **From Microsoft Learn** - Bloom filter indexes are deprecated. Replace them with predictive I/O or liquid clustering for data skipping on Delta Lake tables, and remove existing indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/bloom-filters](https://learn.microsoft.com/en-us/azure/databricks/optimizations/bloom-filters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Do not use Bloom filter indexes. Azure Databricks has deprecated this feature. Databricks recommends removing any existing Bloom filter indexes from your tables.

Bloom filter indexes are a legacy data skipping mechanism. They add write overhead, are difficult to tune, and are superseded by more effective alternatives.

If your tables have Bloom filter indexes, replace them with one of the recommended alternatives, and then drop the indexes.

## Recommended alternatives

Use these features instead:

- **[Predictive I/O](<predictive_io.md>)**: On Photon-enabled compute with Databricks Runtime 12.2 and above, predictive I/O performs file skipping on all columns automatically. It fully supersedes Bloom filter indexes, which only add write overhead when Photon is enabled.
- **[Liquid clustering](<clustering/_index.md>)**: In Databricks Runtime 13.3 and above, liquid clustering improves data skipping by organizing data based on frequently filtered columns.

## Remove existing Bloom filter indexes

If you have existing Bloom filter indexes on your tables, drop them to eliminate unnecessary write overhead:

```sql
DROP BLOOMFILTER INDEX ON TABLE table_name
```

For syntax details, see [DROP BLOOM FILTER INDEX](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-drop-bloomfilter-index).

After dropping all Bloom filter indexes, run [VACUUM](<vacuum/_index.md>) to clean up the underlying index files in the `_delta_index` directory.
