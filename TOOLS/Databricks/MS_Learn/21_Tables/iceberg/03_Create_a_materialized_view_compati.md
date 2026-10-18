---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg/03_Create_a_materialized_view_compati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/iceberg/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Apache Iceberg in Azure Databricks? - Create a materialized view compatible with external Iceberg readers

[← Access Iceberg tables using external systems](<02_Access_Iceberg_tables_using_extern.md>) · [Partition evolution →](<04_Partition_evolution.md>) · section 3/5 of [What is Apache Iceberg in Azure Databricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Apache Iceberg on Azure Databricks supports managed and foreign Iceberg tables in Unity Catalog with ACID transactions, schema evolution, and time travel.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/iceberg/](https://learn.microsoft.com/en-us/azure/databricks/iceberg/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Managed Iceberg materialized views are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To enable this feature, reach out to your Databricks account team.

You can create a [materialized view](<../../09_Data_warehousing/materialized/_index.md>) that is compatible with external Iceberg readers. To create one, use `USING ICEBERG` in the `CREATE MATERIALIZED VIEW` statement. For the complete syntax, see [CREATE MATERIALIZED VIEW (pipelines)](<../../07_Data_Engineering/ldp_sql_ref_create_materialized_view/_index.md>). For full requirements, see [Enable external data access to streaming tables and materialized views](<../../06_Data_guides/external_for_pipelines/_index.md>).

```sql
CREATE MATERIALIZED VIEW <mv_name>
USING ICEBERG
AS
SELECT * FROM samples.nyctaxi.trips;
```

After you create the materialized view, run `REPAIR TABLE` with `SYNC METADATA`. See [REPAIR TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-repair-table).

```sql
REPAIR TABLE <mv_name> SYNC METADATA;
```

External Iceberg readers can read the materialized view but can't write to it. To read the materialized view from an external Iceberg reader, see [Enable external data access to streaming tables and materialized views](<../../06_Data_guides/external_for_pipelines/_index.md>).
