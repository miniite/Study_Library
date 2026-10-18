---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_sink"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-sink"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# create_sink

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-sink)

<!-- explainer:start -->
> **From Microsoft Learn** - Register an Apache Kafka, Azure Event Hubs, or Delta Lake target as a sink in Lakeflow pipelines with the `create_sink()` Python function.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-sink](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-sink); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `create_sink()` function writes to an event streaming service such as Apache Kafka or Azure Event Hubs or to a Delta table from a declarative pipeline. After creating a sink with the `create_sink()` function, you use the sink in an [append flow](<flows.md#append-flows>) or [update flow](<ldp_python_ref_update_flow.md>) to write data into the sink. Append and update flows are the only flow types supported with the `create_sink()` function. Other flow types, such as `create_auto_cdc_flow`, are not supported. For details about other types of sinks in Lakeflow pipelines, see [Sinks in Lakeflow pipelines](<sinks.md>).

The Delta sink supports Unity Catalog external and managed tables and Hive metastore managed tables. Table names must be fully qualified. For example, Unity Catalog tables must use a three-tier identifier: `<catalog>.<schema>.<table>`. Hive metastore tables must use `<schema>.<table>`.

Note

- Running a [full refresh update](<updates/_index.md>) does not clear data from sinks. Any reprocessed data is appended to the sink, and existing data is not altered.
- Expectations are not supported with the `sink` API.

## Syntax

```python
from pyspark import pipelines as dp

dp.create_sink(name=<sink_name>, format=<format>, options=<options>)
```

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | `str` | Required. A string that identifies the sink and is used to reference and manage the sink. Sink names must be unique to the pipeline, including across all source code files that are part of the pipeline. |
| `format` | `str` | Required. A string that defines the output format, either `kafka` or `delta`. |
| `options` | `dict` | A list of sink options, formatted as `{"key": "value"}`, where the key and value are both strings. All Databricks Runtime options supported by the Kafka and Delta sinks are supported.   - For Kafka options, see [Configure the Kafka Structured Streaming writer](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/#configure-write). - For Delta options, see [Use Delta Lake tables as a sink](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#stream-sink). |

## Examples

```python
from pyspark import pipelines as dp

# Create a Kafka sink
dp.create_sink(
  "my_kafka_sink",
  "kafka",
  {
    "kafka.bootstrap.servers": "host:port",
    "topic": "my_topic"
  }
)

# Create an external Delta table sink with a file path
dp.create_sink(
  "my_delta_sink",
    "delta",
    { "path": "/path/to/my/delta/table" }
)

# Create a Delta table sink using a table name
dp.create_sink(
  "my_delta_sink",
    "delta",
    { "tableName": "my_catalog.my_schema.my_table" }
)
```
