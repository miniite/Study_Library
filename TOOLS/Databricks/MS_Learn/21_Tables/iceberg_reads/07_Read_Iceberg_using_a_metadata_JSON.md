---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/07_Read_Iceberg_using_a_metadata_JSON"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Read Iceberg using a metadata JSON path

[← Manually trigger Iceberg metadata conversion](<06_Manually_trigger_Iceberg_metadata.md>) · [VACUUM and Iceberg metadata cleanup →](<08_VACUUM_and_Iceberg_metadata_cleanu.md>) · section 7/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some Iceberg clients, such as BigQuery, require that you provide a path to versioned metadata files to register external Iceberg tables. Each time Azure Databricks converts a new version of the Delta Lake table to Iceberg, it creates a new metadata JSON file.

For configuration details, refer to the documentation for your specific Iceberg reader client.

Delta Lake stores Iceberg metadata under the table directory using the following pattern:

```
<table-path>/metadata/<version-number>-<uuid>.metadata.json
```

On Azure Databricks, you can review this metadata location by doing one of the following:

- Reviewing the `Delta Uniform Iceberg` section returned by `DESCRIBE EXTENDED table_name`.
- Reviewing table metadata with Catalog Explorer.

Important

Path-based Iceberg reader clients might require manually updating and refreshing metadata JSON paths to read current table versions. You might encounter errors when querying Iceberg tables using out-of-date versions as Parquet data files are removed from the Delta Lake table with `VACUUM`. See [VACUUM and Iceberg metadata cleanup](#vacuum-iceberg-metadata-cleanup).
