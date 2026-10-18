---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/07_Materialization_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - Materialization lifecycle

[← Automatic query rewrite](<06_Automatic_query_rewrite.md>) · [overview ↑](<_index.md>) · section 7/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section explains how materializations are created, managed, and refreshed throughout their lifecycle.

### Create and modify

When you create or modify a metric view (using `CREATE`, `ALTER`, or Catalog Explorer), the metric view definition updates immediately. Materialized views refresh asynchronously in the background using a managed pipeline.

To define a new materialization in the Catalog Explorer editor:

1. Click **Materializations**.
2. Click **Schedule** to set a schedule. You can select an interval period or set the materialization to run at a specific time.
3. Select a **Type**. Only one unaggregated materialization is allowed per metric view. For more information, see [Types of materializations for metric views](#types).
4. Use the **Fields** drop-down to select the fields to include in the materialization.
5. Use the **Measures** drop-down to select the measures to include.

When you create a metric view, Databricks creates a Lakeflow pipeline and schedules an initial update immediately if there are materialized views specified. The metric view remains queryable without materializations by falling back to querying from the source data.

When you modify a metric view, Databricks doesn't schedule new updates, unless you are enabling materialization for the first time. Materialized views aren't used for automatic query rewrite until the next scheduled update is complete.

Changing the materialization schedule doesn't trigger a refresh.

Without a schedule, the pipeline runs an initial update on creation, but subsequent refreshes must be triggered manually or the data goes stale. Databricks recommends always defining a schedule so that data stays fresh, unless you are testing or prototyping.

See [Manual refresh](#manual-refresh) for finer control over refresh behavior.

### Inspect underlying pipeline

Materialization for metric views is implemented using Lakeflow pipelines. You can access the pipeline in two ways:

- **In Catalog Explorer**: The **Overview** tab for the metric view includes a direct link under the **Refresh Schedule** heading. To learn how to access Catalog Explorer, see [What is Catalog Explorer?](<../../06_Data_guides/catalog_explorer.md>).
- **Using SQL**: Run `DESCRIBE EXTENDED`. The **Refresh Information** section contains the pipeline link and the current refresh status.

```sql
DESCRIBE EXTENDED my_metric_view;
```

Example output:

```Output
-- Returns additional metadata such as parent schema, owner, access time etc.
> DESCRIBE EXTENDED my_metric_view;
                      col_name                       data_type    comment
 ------------------------------- ------------------------------ ----------
                           ...                             ...        ...

 # Detailed Table Information
                           ...                             ...

                      Language                            YAML
              Table properties                             ...
 # Refresh Information
         Latest Refresh Status                       Succeeded
                Latest Refresh                     https://...
              Refresh Schedule                   EVERY 6 HOURS
```

### Manual refresh

From the link to the Lakeflow pipeline page, you can manually start a pipeline update to update the materializations. You can also trigger a manual refresh using the following SQL command:

```sql
REFRESH MATERIALIZED VIEW <metric-view-name>
```

### Incremental refresh

The materialized views use incremental refresh whenever possible and have the same limitations as standard materialized views regarding data sources and plan structure.

For details on prerequisites and restrictions, see [Incremental refresh for materialized views](<../../07_Data_Engineering/incremental_refresh/_index.md>).

## Billing

Refreshing materialized views incurs Lakeflow pipelines usage charges. To find the DBU consumption of the pipeline, see [What is the DBU consumption of a serverless pipeline?](<../../25_Administration/system_tables_c4c93c/_index.md>).

## Known restrictions

The following restrictions apply to materialization for metric views:

- You can't materialize a metric view that defines parameters.
- After a materialization is created for a metric view, you can't change the owner.
- Databricks doesn't support group ownership of materialized metric views.
- Only the exact match strategy is eligible for metric views with one-to-many joins.
- The materialization `schedule` doesn't support the `TRIGGER ON UPDATE` clause.
