---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/09_Limitations_and_troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Limitations and troubleshooting

[← Data type mapping](<08_Data_type_mapping.md>) · [overview ↑](<_index.md>) · section 9/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can see per-table status (snapshotting, skipped, or streaming) in the **Lakebase CDF** tab, or by running this in Lakebase:

```sql
SELECT * FROM wal2delta.tables;
```

**Common reasons a table does not appear in the feed:**

- **`REPLICA IDENTITY FULL` not set:** Run `ALTER TABLE <table_name> REPLICA IDENTITY FULL;` for the table. See [Step 1: Set replica identity full](#step-1-set-replica-identity-full).
- **Partitioned tables:** Lakebase partitioned tables are not supported. A schema that contains partitioned tables causes those tables to fail.
- **Empty tables:** A table is only synced if it contains data. A table with zero rows does not appear in the feed until at least one row exists.

Warning

Do not modify the destination `lb_<table_name>_history` Delta tables in the following ways:

- Do not add [row filters or column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>). CDF stops writing to a destination table once you apply a row filter or column mask to it.
- Do not enable [Delta Lake change data feed](<../../21_Tables/change_data_feed/_index.md>) on a destination table. It breaks the `ALTER TABLE` re-snapshot that CDF runs when the source schema changes.

Note

**Private endpoint on destination storage:** Lakebase CDF is not supported when the managed storage for your destination Unity Catalog catalog is reachable only through a private endpoint. Examples include an AWS PrivateLink interface endpoint, or an Azure private endpoint with public network access to the storage account disabled. As a workaround, configure a catalog whose managed storage is publicly reachable, and use that catalog as your CDF destination.

## Next steps

- **Build incremental ETL** with [Spark Declarative Pipelines](<../../07_Data_Engineering/ldp.md>). See [Tutorial: Build an ETL pipeline using change data capture](<../../07_Data_Engineering/tutorial_pipelines/_index.md>) for a full walkthrough.
- **Query the bronze layer** with [Databricks SQL](<../../09_Data_warehousing/sql.md>). See [Get started with data warehousing using Databricks SQL](<../../09_Data_warehousing/get_started.md>).
- **Audit history** with [time travel queries](<../../21_Tables/history/_index.md>) on the destination Delta tables.
