---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_update_flow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-update-flow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# update_flow

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-update-flow)

<!-- explainer:start -->
> **From Microsoft Learn** - Add an update flow to a sink in a pipeline with the `@dp.update_flow` Python decorator, which emits only changed rows and supports stateful aggregations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-update-flow](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-update-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `@dp.update_flow` decorator to create an update flow. Update flows write to sinks using update output mode, emitting only the rows that changed in each batch. Unlike [append flows](<ldp_python_ref_append_flow.md>), they support stateful aggregations without requiring a watermark.

Update flows can only target sinks. Delta tables are not supported.

## Syntax

```python
from pyspark import pipelines as dp

dp.create_sink("<sink-name>", "<format>", {"<key>": "<value>"})

@dp.update_flow(
  target = "<sink-name>",
  name = "<flow-name>", # optional, defaults to function name
  depends_on = "<flow-name>", # optional, Public Preview
  spark_conf = {"<key>" : "<value>", "<key>" : "<value>"}, # optional
  comment = "<comment>") # optional
def <function-name>():
  return (<streaming-query>)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| function | `function` | Required. A function that returns an Apache Spark streaming DataFrame from a user-defined query. |
| `target` | `str` | Required. The name of the sink this flow writes to. |
| `name` | `str` | The flow name. If not provided, defaults to the function name. |
| `depends_on` | `str` or `list` | Public Preview. One or more flow names that must complete successfully before this flow starts. Accepts a single flow name or a list of names. In a continuous pipeline, each predecessor must be a one-time (`once`) flow. This orders flow execution only; it does not change how the flow runs. See [Order pipeline flow execution with depends\_on](<flows_depends_on/_index.md>). |
| `comment` | `str` | A description for the flow. |
| `spark_conf` | `dict` | A dict of Spark configurations for the execution of this query. These configurations override confs set for the destination, pipeline, or cluster. |

## Examples

### Aggregation to a Kafka sink

Write stateful aggregation results to a Kafka sink:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

dp.create_sink("event_counts_sink", "kafka", {
    "kafka.bootstrap.servers": broker_address,
    "topic": output_topic,
})

@dp.update_flow(
    name="event_counts_flow",
    target="event_counts_sink",
)
def event_counts():
    return (
        spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", broker_address)
            .option("subscribe", input_topic)
            .load()
            .selectExpr("CAST(key AS STRING) AS event_type")
            .groupBy(col("event_type"))
            .count()
    )
```

### Real-time mode

Use `spark_conf` to configure an update flow for [real-time mode](<real_time/_index.md>):

```python
from pyspark import pipelines as dp

dp.create_sink("my_kafka_sink", "kafka", {
    "kafka.bootstrap.servers": broker_address,
    "topic": output_topic,
})

@dp.update_flow(
    name="my_rtm_flow",
    target="my_kafka_sink",
    spark_conf={
        "pipelines.trigger": "RealTime",
        "pipelines.trigger.interval": "5 minutes",
    }
)
def my_real_time_flow():
    return (
        spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", broker_address)
            .option("subscribe", input_topic)
            .load()
    )
```

## Limitations

- Delta table sinks are not supported as targets for update flows.
