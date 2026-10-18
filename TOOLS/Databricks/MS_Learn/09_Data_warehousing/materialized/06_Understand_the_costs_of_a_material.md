---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/06_Understand_the_costs_of_a_material"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - Understand the costs of a materialized view

[← Drop a materialized view](<05_Drop_a_materialized_view.md>) · [Limitations →](<07_Limitations.md>) · section 6/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you run `CREATE MATERIALIZED VIEW` or `REFRESH MATERIALIZED VIEW`, Azure Databricks automatically creates and runs a serverless pipeline to process the operation. This pipeline is independent of the Databricks SQL warehouse or compute resource from which you submitted the command. The cluster size of your warehouse does not limit the compute or cost used by the refresh.

- The refresh pipeline runs on serverless compute, billed as serverless Lakeflow pipelines DBUs.
- The serverless pipeline is separate from your warehouse. Compute from your warehouse is only used to coordinate the operation, not to perform the data processing.
- Cost scales with the volume of data processed, not the size of your SQL warehouse.
- To monitor Materialized view refresh costs, use system tables. See [What is the DBU consumption of a materialized view or streaming table?](<../../25_Administration/system_tables_c4c93c/_index.md>).
- To view the underlying pipeline that manages your materialized view:
  1. Click **Jobs & Pipelines** in the left sidebar of your Azure Databricks workspace.
  2. Click **Pipeline type**. Then, select **MV/ST** to see standalone materialized views.

Note

You might incur serverless compute charges even when the originating warehouse uses dedicated compute.

## Enabling row tracking

To support incremental refreshes from Delta tables, row tracking must be enabled for those source tables. If you recreate a source table, you must re-enable row tracking.

The following example shows how to enable row tracking on a table:

```sql
ALTER TABLE source_table SET TBLPROPERTIES (delta.enableRowTracking = true);
```

For more details, see [Row tracking in Azure Databricks](<../../21_Tables/row_tracking.md>)
