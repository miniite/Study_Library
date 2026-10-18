---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/where_is_dlt"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/where-is-dlt"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What happened to Delta Live Tables (DLT)?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/where-is-dlt)

<!-- explainer:start -->
> **From Microsoft Learn** - Delta Live Tables (DLT) is now Lakeflow pipelines. Existing DLT code runs with no migration required, though some Python API names and SKUs have changed.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/where-is-dlt](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/where-is-dlt); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The product formerly known as Delta Live Tables (DLT) has been updated to Lakeflow pipelines. If you have previously used DLT, there is no migration required to use Lakeflow pipelines: your code will still work. There are changes that you can make to better take advantage of Lakeflow pipelines, both now and in the future, as well as to introduce compatibility with the Apache Spark™ Declarative Pipelines (beginning in Apache Spark 4.1).

In Python code, references to `import dlt` can be replaced with `from pyspark import pipelines as dp`, which also requires the following changes:

- `@dlt` is replaced with `@dp`.
- The `@table` decorator is now used to create streaming tables, and the new `@materialized_view` decorator is used to create materialized views.
- `@view` is now `@temporary_view`.

For more details on the Python API name changes, and differences between Lakeflow pipelines and Apache Spark Declarative Pipelines, see [What happened to `@dlt`?](<python_ref.md#dlt-or-pipeline>) in the pipelines Python reference.

Note

There are still some references to the DLT name in Databricks. The classic SKUs for Lakeflow pipelines still begin with `DLT`, and event log schemas with `dlt` in the name have not changed. Python APIs that used `dlt` in the name can still be used, but Databricks recommends moving to the new names.

## Additional resources

- [Spark Declarative Pipelines on Lakeflow](<ldp.md>)
- [Lakeflow pipelines product page](https://www.databricks.com/product/data-engineering/spark-declarative-pipelines)
