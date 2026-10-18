---
id: "TOOLS/Databricks/MS_Learn/21_Tables/predictive_optimization/03_Check_why_predictive_optimization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Predictive optimization for Unity Catalog managed tables - Check why predictive optimization skipped a table

[← Enable predictive optimization](<02_Enable_predictive_optimization.md>) · [overview ↑](<_index.md>) · section 3/3 of [Predictive optimization for Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Predictive optimization automatically runs `OPTIMIZE`, `VACUUM`, and `ANALYZE` on Unity Catalog managed Delta Lake and Apache Iceberg tables on Azure Databricks, eliminating manual maintenance and reducing storage costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization](https://learn.microsoft.com/en-us/azure/databricks/optimizations/predictive-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On Databricks Runtime 18 LTS and above, after predictive optimization evaluates a managed table, you can check why an operation was skipped in two ways:

- Query the table with `DESCRIBE TABLE EXTENDED ... AS JSON`.
- Use the **History** tab in Catalog Explorer.

Results might take up to 24 hours to appear.

### Use `DESCRIBE TABLE EXTENDED ... AS JSON`

`DESCRIBE TABLE EXTENDED ... AS JSON` returns a `predictive_optimization_evaluations` field in the output. This field lists each operation type and the most recent evaluation result for it.

To check evaluation results for a table, run the following:

```sql
DESCRIBE TABLE EXTENDED catalog_name.schema_name.table_name AS JSON
```

The `predictive_optimization_evaluations` field shows the most recent result for each operation type. Only the latest evaluation is shown with no history. Operation types include:

- `COMPACTION`
- `CLUSTERING`
- `AUTO_CLUSTERING_COLUMN_SELECTION`
- `VACUUM`

The evaluation output does not show skip reasons for `ANALYZE` operations.

### Use the history tab in Catalog Explorer

You can view skip reasons in the **History** tab for a table in Catalog Explorer. In the **Operation** column, the *Auto* label indicates the operation ran, and the *Not applied* label indicates the operation was skipped. The *Auto* label includes predictive optimization and other automatic operations, such as streaming auto-compaction.

To filter which operations appear, use the dropdown in the **History** tab. Select **All runs** to show every operation, **Automatic runs** to show only automatic operations such as predictive optimization, or **Manual runs** to show only operations that were triggered manually. To find skipped predictive optimization operations, select **Automatic runs**, then look for rows with the *Not applied* label.

![History tab with the run type dropdown expanded, showing All runs, Automatic runs, and Manual runs, and a skipped VACUUM operation labeled Not applied](<../../_media/po_skip_reasons_run_type_dropdown_8582d5_39cb90.png>)

To view the skip reason, click a row with the *Not applied* label in the **Operation** column.

![Catalog Explorer history tab showing predictive optimization skip reasons](<../../_media/po_skip_reasons_catalog_explorer_dfb44c_d8af8f.png>)

The following table shows how the operation types in the `DESCRIBE TABLE EXTENDED` output map to operations shown in Catalog Explorer:

| `DESCRIBE TABLE EXTENDED` operation type | Catalog Explorer operation | Description |
| --- | --- | --- |
| `COMPACTION` | `OPTIMIZE` | File compaction to improve query performance |
| `CLUSTERING` | `OPTIMIZE` | Incremental liquid clustering |
| `AUTO_CLUSTERING_COLUMN_SELECTION` | `AUTO LIQUID` | Evaluation or evolution of liquid clustering keys |
| `VACUUM` | `VACUUM` | Removal of data files no longer referenced by the table |

## Track predictive optimization with system tables

Databricks provides the system table `system.storage.predictive_optimization_operations_history` for observability into predictive optimization operations, costs, and impact. See [Predictive optimization system table reference](<../../25_Administration/predictive_optimization/_index.md>).

## Private link error message

If the system table marks operations as failed with `FAILED: PRIVATE_LINK_SETUP_ERROR`, serverless private link might not be correctly configured. See [Configure private connectivity to Azure resources](<../../26_Security_compliance/serverless_private_link/_index.md>).

## Limitations

Predictive optimization does not run on the following table types:

- Tables loaded to a workspace as OpenSharing recipients
- External tables
