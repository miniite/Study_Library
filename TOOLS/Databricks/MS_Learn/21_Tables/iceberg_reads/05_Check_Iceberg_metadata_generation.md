---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/05_Check_Iceberg_metadata_generation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Check Iceberg metadata generation status

[← Iceberg metadata generation](<04_Iceberg_metadata_generation.md>) · [Manually trigger Iceberg metadata conversion →](<06_Manually_trigger_Iceberg_metadata.md>) · section 5/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Enabling Iceberg reads on a table adds the following fields to Unity Catalog and Iceberg table metadata to track metadata generation status:

| Metadata field | Description |
| --- | --- |
| `converted_delta_version` | The latest version of the Delta Lake table for which Iceberg metadata was successfully generated. |
| `converted_delta_timestamp` | The timestamp of the latest Delta Lake commit for which Iceberg metadata was successfully generated. |

On Azure Databricks, you can review these metadata fields by doing one of the following:

- Reviewing the `Delta Uniform Iceberg` section returned by `DESCRIBE EXTENDED table_name`.
- Reviewing table metadata with Catalog Explorer.

See the documentation for your Iceberg reader client for how to review table properties outside Azure Databricks. For OSS Apache Spark, you can see these properties using the following syntax:

```sql
SHOW TBLPROPERTIES <table-name>;
```
