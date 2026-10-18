---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/real_time/02_Configure_real_time_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use real-time mode in Lakeflow pipelines - Configure real-time mode

[← How real-time mode achieves low latency](<01_How_real_time_mode_achieves_low_la.md>) · [Code examples →](<03_Code_examples.md>) · section 2/4 of [Use real-time mode in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Configure real-time mode in Lakeflow pipelines to achieve sub-second latency for operational streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time](https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Step 1: Set the pipeline to continuous mode

In your pipeline settings, set **Pipeline mode** to **Continuous**, or set it in the pipeline JSON:

```json
{
  "continuous": true
}
```

### Step 2: Enable real-time mode at the pipeline level

In your pipeline settings, add the following key to the Spark configuration under **Advanced > Spark config**:

```ini
spark.databricks.streaming.realTimeMode.enabled = true
```

You can also set this in the pipeline JSON:

```json
{
  "continuous": true,
  "spark_conf": {
    "spark.databricks.streaming.realTimeMode.enabled": "true"
  }
}
```

### Step 3: Define a real-time update flow

Real-time mode requires an update flow. Use `dp.create_sink()` to define the output target, then use the [`@dp.update_flow`](<../ldp_python_ref_update_flow.md>) decorator with `pipelines.trigger` set to `"RealTime"` and `target` pointing to the sink.

```python
from pyspark import pipelines as dp

# Define the output sink
dp.create_sink(
    "my_kafka_sink",
    "kafka",
    {
        "kafka.bootstrap.servers": "<bootstrap-servers>",
        "topic": "<output-topic>",
    }
)

# Define the real-time update flow targeting the sink
@dp.update_flow(
    name="my_rtm_flow",
    target="my_kafka_sink",
    spark_conf={
        "pipelines.trigger": "RealTime",
        "pipelines.trigger.interval": "5 minutes",  # optional; defaults to 5 minutes
    }
)
def my_real_time_flow():
    return (
        spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", "<bootstrap-servers>")
            .option("subscribe", "<input-topic>")
            .load()
    )
```

Flow-level configuration parameters:

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `pipelines.trigger` | Yes | — | Set to `"RealTime"` to enable real-time mode for this flow. |
| `pipelines.trigger.interval` | No | `"5 minutes"` | Checkpoint interval. Controls how often state and offsets are committed. Shorter values improve recoverability; longer values reduce overhead. |
