---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/properties/04_Pipelines_trigger_interval"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline properties reference - Pipelines trigger interval

[← Pipeline table properties](<03_Pipeline_table_properties.md>) · [Cluster attributes that are not user-settable →](<05_Cluster_attributes_that_are_not_us.md>) · section 4/5 of [Pipeline properties reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Reference for Lakeflow pipelines configuration settings, table properties, trigger intervals, and cluster attributes that are not user-settable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/properties](https://learn.microsoft.com/en-us/azure/databricks/ldp/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can specify a pipeline trigger interval for the entire pipeline or as part of a dataset declaration. See [Set trigger interval for continuous pipelines](<../pipeline_mode.md#trigger-interval>).

- `pipelines.trigger.interval`

  The default is based on flow type:

  - Five seconds for streaming queries.
  - One minute for complete queries when all input data is from Delta sources.
  - Ten minutes for complete queries when some data sources may be non-Delta.

  The value is a number plus the time unit. The following are the valid time units:

  - `second`, `seconds`
  - `minute`, `minutes`
  - `hour`, `hours`
  - `day`, `days`

  You can use the singular or plural unit when defining the value, for example:

  - `{"pipelines.trigger.interval" : "1 hour"}`
  - `{"pipelines.trigger.interval" : "10 seconds"}`
  - `{"pipelines.trigger.interval" : "30 second"}`
  - `{"pipelines.trigger.interval" : "1 minute"}`
  - `{"pipelines.trigger.interval" : "10 minutes"}`
  - `{"pipelines.trigger.interval" : "10 minute"}`

  *Lakeflow pipelines only*

Databricks recommends setting `pipelines.trigger.interval` on individual tables because streaming and batch queries have different defaults. Set the value on the pipeline only when processing requires controlling updates for the entire pipeline graph.

To set the interval on a table in Python, use the `spark_conf` argument:

```python
@dp.table(
  spark_conf={"pipelines.trigger.interval" : "10 seconds"}
)
def <function-name>():
    return (<query>)
```

To set the interval on the datasets that follow it in SQL, use `SET`:

```sql
SET pipelines.trigger.interval=10 seconds;

CREATE OR REFRESH MATERIALIZED VIEW TABLE_NAME
AS SELECT ...
```

To set the interval on the entire pipeline, add it to the `configuration` object in the pipeline specification:

```json
{
  "configuration": {
    "pipelines.trigger.interval": "10 seconds"
  }
}
```
