---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/materialized_views"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/materialized-views"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialized views

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/materialized-views)

<!-- explainer:start -->
> **From Microsoft Learn** - A materialized view in Lakeflow pipelines caches query results and refreshes them incrementally, for transformations and aggregations reused by many datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/materialized-views](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/materialized-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Like standard views, materialized views are the results of a query and you access them the same way you would a table. Unlike standard views, which recompute results on every query, materialized views cache the results and refresh them on a specified interval. Because a materialized view is precomputed, queries against it can run much faster than against regular views.

For guidance on when to use materialized views versus streaming tables or views, see [What are pipelines?](<pipelines.md>).

A materialized view is a declarative pipeline object. It includes a *query* that defines it, a [flow](<flows.md>) to update it, and the cached results for fast access. A materialized view:

- Tracks changes in upstream data.
- On trigger, incrementally processes the changed data and applies the necessary transformations.
- Maintains the output table, in sync with the source data, based on a specified refresh interval.

Materialized views are a good choice for many transformations:

- You apply reasoning over cached results instead of rows. In fact, you simply write a query.
- They are always correct at the time of their update. All required data is processed, even if it arrives late or out of order.
- They are often incremental. Azure Databricks tries to choose the appropriate strategy that minimizes the cost of updating a materialized view.

## How materialized views work

The following diagram illustrates how materialized views work.

![Diagram that shows how mvs work](<../_media/mv_ingestion_9dc727_605be4.png>)

Materialized views are defined and updated by a single pipeline. You can explicitly define materialized views in the source code of the pipeline. Tables defined by a pipeline can't be changed or updated by any other pipeline.

Note

When you create a standalone materialized view, outside of a Lakeflow pipeline, Azure Databricks creates a pipeline that is used to update the view. You can see the pipeline by selecting **Jobs & Pipelines** from the left navigation in your workspace. You can add the **Pipeline type** column to your view. Materialized views defined in a pipeline have a type of `ETL`. Standalone materialized views have a type of `MV/ST`. See [Use standalone materialized views](<../09_Data_warehousing/materialized/_index.md>).

Azure Databricks uses Unity Catalog to store metadata about the view, including the query and additional system views for incremental updates. Azure Databricks materializes the cached data in cloud storage. Azure Databricks stores some backing data in the `__databricks_internal` catalog. See [The `__databricks_internal` catalog](<../06_Data_guides/catalogs.md#databricks-internal>).

Note

Azure Databricks creates internal tables to support materialized view incremental refresh. These tables appear in `system.information_schema.tables` but are not visible in Catalog Explorer or other workspace UI surfaces.

The following example joins two tables together and keeps the result up to date using a materialized view.

### Python

```python
from pyspark import pipelines as dp

@dp.materialized_view
def regional_sales():
  partners_df = spark.read.table("partners")
  sales_df = spark.read.table("sales")

  return (
    partners_df.join(sales_df, on="partner_id", how="inner")
  )
```

### SQL

```sql
CREATE OR REPLACE MATERIALIZED VIEW regional_sales
  AS SELECT *
  FROM partners
    INNER JOIN sales USING (partner_id);
```

## Automatic incremental updates

When the pipeline defining a materialized view is triggered, the view is automatically kept up to date, often incrementally. Azure Databricks attempts to process only the data that must be processed to keep the materialized view up to date. A materialized view always shows the correct result, even if it requires fully recomputing the query result from scratch, but often Azure Databricks makes only incremental updates to a materialized view, which can be far less costly than a full recomputation.

The diagram below shows a materialized view called `sales_report`, which is the result of joining two upstream tables called `clean_customers` and `clean_transactions`, and grouping by country. An upstream process inserts 200 rows into `clean_customers` in three countries (USA, Netherlands, UK) and updates 5,000 rows in `clean_transactions` corresponding to these new customers. The `sales_report` materialized view is incrementally updated for only the countries that have new customers or corresponding transactions. In this example, three rows update instead of the entire sales report.

![MV incremental update example](<../_media/mv_update_cf9fec_62f837.png>)

For more details about how incremental refresh works in materialized views, see [Incremental refresh for materialized views](<incremental_refresh/_index.md>).

## Materialized view limitations

Materialized views have the following limitations:

- Since updates create correct queries, some changes to inputs will require a full recomputation of a materialized view, which can be expensive.
- They are not designed for low-latency use cases. The latency of updating a materialized view is in the seconds or minutes, not milliseconds.
- Not all computations can be incrementally computed.
- Azure Databricks attempts to detect when a UDF used in a materialized view changes behavior and perform a full refresh to apply the updated UDF. However, UDFs that call other functions or libraries may change behavior in ways that Azure Databricks does not recognize. One example of this is when a called library is upgraded. When the behavior of a UDF changes, it is your responsibility to perform a full refresh on any materialized view that uses it.
- Materialized views do not support `CLONE`. You cannot use a materialized view as the source or target of a deep or shallow clone. For more information, see [Limitations](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view#mv-limitations).
- To view the pipeline that backs a materialized view, a non-admin user needs the `REFRESH` privilege on the materialized view in addition to permissions on the pipeline. See [Who can view a pipeline and its output?](<privileges.md#view-pipeline-and-output>).

## Additional resources

- [Incremental refresh for materialized views](<incremental_refresh/_index.md>)
- [Use standalone materialized views](<../09_Data_warehousing/materialized/_index.md>)
- [Monitor standalone materialized views](<../09_Data_warehousing/materialized_monitor/_index.md>)
