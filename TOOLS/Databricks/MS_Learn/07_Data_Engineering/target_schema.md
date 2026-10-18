---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/target_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/target-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set the target catalog and schema

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/target-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure the default catalog and schema for a pipeline, or override the pipeline defaults to read or write datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/target-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/target-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The **Default location for data assets** section of the pipeline configuration UI sets the default catalog and schema for a pipeline. This default catalog and schema are used for all dataset definitions and table reads, unless overridden within the query.

Note

Legacy publishing mode uses the `LIVE` virtual schema to achieve similar behavior. In the default publishing mode (used by all new pipelines), the `LIVE` keyword is ignored. See [LIVE schema (legacy)](<live_schema.md>).

## Target a dataset in a different catalog or schema

Lakeflow pipelines support three-tier identifier resolution semantics. Databricks recommends using fully-qualified identifiers for queries and statements that target datasets other than the defaults configured for your pipeline. See [Unity Catalog identifier resolution](<../06_Data_guides/query/_index.md>). For example, to create a materialized view called `regional_sales` in the `main` catalog and `stores` schema, which are not your pipeline defaults, fully qualify the name, as `main.stores.regional_sales`:

### Python

```python
from pyspark import pipelines as dp

@dp.materialized_view(name="main.stores.regional_sales")
def func():
  return spark.read.table("partners");
```

### SQL

```sql
CREATE OR REPLACE MATERIALIZED VIEW main.stores.regional_sales
  AS SELECT *
  FROM partners;
```

Pipelines support the SQL commands `USE CATALOG catalog_name` and `USE SCHEMA schema_name`. Run these commands to set the current catalog and schema scoped to the file or notebook containing these commands. Operations that follow these commands in the source code file and use unqualified or partially-qualified identifiers resolve to the current catalog and schema rather than the default values set in the pipeline configuration. See [What is the current catalog and schema?](<../06_Data_guides/query/_index.md>).

## What happens if a dataset does not exist?

The following table describes the behavior when pipeline source code references datasets that don't exist:

| Operation | Outcome |
| --- | --- |
| Read | If a table, materialized view, streaming table, or view does not exist for the specified identifier, the update fails. |
| Write | If a materialized view, streaming table, view, or sink does not exist for the specified identifier, the update attempts to create the dataset. If necessary, the update also creates the specified schema. |

Important

You might receive an error message that states a dataset does not exist if you do not have sufficient privileges to view the dataset.

You must have sufficient privileges to read, write, and create datasets with Lakeflow pipelines. See [Requirements](<unity_catalog/_index.md>).
