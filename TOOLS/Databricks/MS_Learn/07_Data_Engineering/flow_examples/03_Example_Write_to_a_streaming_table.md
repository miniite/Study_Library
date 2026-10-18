---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flow_examples/03_Example_Write_to_a_streaming_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use flows in Lakeflow pipelines - Example: Write to a streaming table from multiple Kafka topics

[← Example: Define a flow separately from its target](<02_Example_Define_a_flow_separately_f.md>) · [Example: Run a one-time data backfill →](<04_Example_Run_a_one_time_data_backfi.md>) · section 3/6 of [Use flows in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use flows in Lakeflow pipelines: create default and explicit flows, write to a streaming table from multiple sources, backfill data, and replace UNION queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples creates a streaming table named `kafka_target` and writes to that streaming table from two Kafka topics:

### Python

```python
from pyspark import pipelines as dp

dp.create_streaming_table("kafka_target")

# Kafka stream from multiple topics
@dp.append_flow(target = "kafka_target")
def topic1():
  return (
    spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", "host1:port1,...")
      .option("subscribe", "topic1")
      .load()
  )

@dp.append_flow(target = "kafka_target")
def topic2():
  return (
    spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", "host1:port1,...")
      .option("subscribe", "topic2")
      .load()
  )
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE kafka_target;

CREATE FLOW
  topic1
AS INSERT INTO
  kafka_target BY NAME
SELECT * FROM
  read_kafka(bootstrapServers => 'host1:port1,...', subscribe => 'topic1');

CREATE FLOW
  topic2
AS INSERT INTO
  kafka_target BY NAME
SELECT * FROM
  read_kafka(bootstrapServers => 'host1:port1,...', subscribe => 'topic2');
```

To learn more about the `read_kafka()` table-valued function used in the SQL queries, see [read\_kafka](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_kafka) in the SQL language reference.

In Python, you can programmatically create multiple flows that target a single table. The following example shows this pattern for a list of Kafka topics.

Note

This pattern has the same requirements as using a `for` loop to create tables. You must explicitly pass a Python value to the function defining the flow. See [Create tables in a `for` loop](<../python_dev/_index.md>).

```python
from pyspark import pipelines as dp

dp.create_streaming_table("kafka_target")

topic_list = ["topic1", "topic2", "topic3"]

for topic_name in topic_list:

  @dp.append_flow(target = "kafka_target", name=f"{topic_name}_flow")
  def topic_flow(topic=topic_name):
    return (
      spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", "host1:port1,...")
        .option("subscribe", topic)
        .load()
    )
```
