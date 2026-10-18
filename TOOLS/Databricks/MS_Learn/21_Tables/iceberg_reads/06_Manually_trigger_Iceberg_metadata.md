---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/06_Manually_trigger_Iceberg_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Manually trigger Iceberg metadata conversion

[← Check Iceberg metadata generation status](<05_Check_Iceberg_metadata_generation.md>) · [Read Iceberg using a metadata JSON path →](<07_Read_Iceberg_using_a_metadata_JSON.md>) · section 6/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can manually trigger Iceberg metadata generation for the latest version of the Delta Lake table. This operation runs synchronously. When it completes, the table contents available in Iceberg reflect the latest version of the Delta Lake table available when the conversion process started.

This operation isn't necessary under normal conditions. Use it to recover from the following:

- A cluster terminates before automatic metadata generation succeeds.
- An error or job failure interrupts metadata generation.
- A client that doesn't support UniForm Iceberg metadata generation writes to the Delta Lake table.

Use the following syntax to trigger Iceberg metadata generation manually:

```sql
MSCK REPAIR TABLE <table-name> SYNC METADATA
```

See [REPAIR TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-repair-table).
