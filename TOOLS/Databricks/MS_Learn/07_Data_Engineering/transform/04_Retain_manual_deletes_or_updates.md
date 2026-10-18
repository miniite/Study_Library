---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/transform/04_Retain_manual_deletes_or_updates"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/transform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data with pipelines - Retain manual deletes or updates

[← Use MLflow models in pipelines](<03_Use_MLflow_models_in_pipelines.md>) · [overview ↑](<_index.md>) · section 4/4 of [Transform data with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Declare transformations in Lakeflow pipelines with Apache Spark operations, UDFs, and MLflow models, including stream-static joins and incremental aggregations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/transform](https://learn.microsoft.com/en-us/azure/databricks/ldp/transform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines allow you to manually delete or update records from a table and do a refresh operation to recompute downstream tables.

By default, pipelines recompute table results based on input data each time they are updated, so you must ensure the deleted record isn't reloaded from the source data. Setting the `pipelines.reset.allowed` table property to `false` prevents refreshes to a table but does not prevent incremental writes to the tables or new data from flowing into the table.

The following diagram illustrates an example using two streaming tables:

- `raw_user_table` ingests raw user data from a source.
- `bmi_table` incrementally computes BMI scores using weight and height from `raw_user_table`.

You want to manually delete or update user records from the `raw_user_table` and recompute the `bmi_table`.

![Retain data diagram](<../../_media/dlt_cookbook_disable_refresh_db978a_d99f6f.png>)

The following code demonstrates setting the `pipelines.reset.allowed` table property to `false` to disable full refresh for `raw_user_table` so that intended changes are retained over time, but downstream tables are recomputed when a pipeline update is run:

```sql
CREATE OR REFRESH STREAMING TABLE raw_user_table
TBLPROPERTIES(pipelines.reset.allowed = false)
AS SELECT * FROM STREAM read_files("/databricks-datasets/iot-stream/data-user", format => "csv");

CREATE OR REFRESH STREAMING TABLE bmi_table
AS SELECT userid, (weight/2.2) / pow(height*0.0254,2) AS bmi FROM STREAM(raw_user_table);
```
