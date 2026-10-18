---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/examples/02_Stateless_query_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Real-time mode examples - Stateless query examples

[← Prerequisites](<01_Prerequisites.md>) · [Stateful query examples →](<03_Stateful_query_examples.md>) · section 2/5 of [Real-time mode examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Explore code examples for real-time mode (RTM) in Structured Streaming, including Kafka and Lakebase sinks, stateful queries, aggregations, and custom sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/real-time/examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Stateless queries process each record independently without maintaining any state between records. These queries are typically simpler and have lower latency than stateful queries because they don't need to manage state storage or perform lookups. Use stateless queries for transformations, filtering, joins with static data, and routing operations.

### Kafka source to Kafka sink

In this example, you read from a Kafka source and write to a Kafka sink.

#### Python

```python
query = (
    spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", broker_address)
        .option("startingOffsets", "earliest")
        .option("subscribe", input_topic)
        .load()
        .writeStream
        .format("kafka")
        .option("kafka.bootstrap.servers", broker_address)
        .option("topic", output_topic)
        .option("checkpointLocation", checkpoint_location)
        .trigger(realTime="5 minutes")
        .outputMode("update")
        .start()
)
```

#### Scala

```scala
import org.apache.spark.sql.streaming.OutputMode
import org.apache.spark.sql.execution.streaming.RealTimeTrigger

spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic)
      .load()
      .writeStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("topic", outputTopic)
      .option("checkpointLocation", checkpointLocation)
      .trigger(RealTimeTrigger.apply())
      .outputMode(OutputMode.Update())
      .start()
```

### Repartition

In this example, you read from a Kafka source, repartition the data into 20 partitions, and write to a Kafka sink.

Due to a current implementation limitation, you must set the Spark configuration `spark.sql.execution.sortBeforeRepartition` to `false` before using the repartition.

#### Python

```python
# Sorting is not supported in repartition with real-time mode, so you must set this to false to achieve low latency.
spark.conf.set("spark.sql.execution.sortBeforeRepartition", "false")

query = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("subscribe", input_topic)
    .option("startingOffsets", "earliest")
    .load()
    .repartition(20)
    .writeStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("topic", output_topic)
    .option("checkpointLocation", checkpoint_location)
    .trigger(realTime="5 minutes")
    .outputMode("update")
    .start()
)
```

#### Scala

```scala
import org.apache.spark.sql.streaming.OutputMode
import org.apache.spark.sql.execution.streaming.RealTimeTrigger

// Sorting is not supported in repartition with real-time mode, so you must set this to false to achieve low latency.
spark.conf.set("spark.sql.execution.sortBeforeRepartition", "false")

spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic)
      .load()
      .repartition(20)
      .writeStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("topic", outputTopic)
      .option("checkpointLocation", checkpointLocation)
      .trigger(RealTimeTrigger.apply())
      .outputMode(OutputMode.Update())
      .start()
```

### Stream-snapshot join (broadcast only)

In this example, you read from Kafka, join the data with a static table, and write to a Kafka sink. Only stream-static joins that broadcast the static table are supported, which means the static table should fit in memory.

#### Python

```python
from pyspark.sql.functions import broadcast, expr

# We assume the static table in the path `static_table_location` has a column 'lookupKey'.

query = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("subscribe", input_topic)
    .option("startingOffsets", "earliest")
    .load()
    .withColumn("joinKey", expr("CAST(value AS STRING)"))
    .join(
        broadcast(spark.read.format("parquet").load(static_table_location)),
        expr("joinKey = lookupKey")
    )
    .selectExpr("value AS key", "value")
    .writeStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("topic", output_topic)
    .option("checkpointLocation", checkpoint_location)
    .trigger(realTime="5 minutes")
    .outputMode("update")
    .start()
)
```

#### Scala

```scala
import org.apache.spark.sql.functions.{broadcast, expr}
import org.apache.spark.sql.streaming.OutputMode
import org.apache.spark.sql.execution.streaming.RealTimeTrigger

spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic)
      .load()
      .join(broadcast(spark.read.format("parquet").load(staticTableLocation)), expr("joinKey = lookupKey"))
      .writeStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("topic", outputTopic)
      .option("checkpointLocation", checkpointLocation)
      .trigger(RealTimeTrigger.apply())
      .outputMode(OutputMode.Update())
      .start()
```

### Union

In this example, you union two Kafka DataFrames from two different topics and write to a Kafka sink.

#### Python

```python
df1 = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("startingOffsets", "earliest")
    .option("subscribe", input_topic_1)
    .load()
)

df2 = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("startingOffsets", "earliest")
    .option("subscribe", input_topic_2)
    .load()
)

query = (
    df1.union(df2)
    .writeStream
    .format("kafka")
    .option("kafka.bootstrap.servers", broker_address)
    .option("topic", output_topic)
    .option("checkpointLocation", checkpoint_location)
    .trigger(realTime="5 minutes")
    .outputMode("update")
    .start()
)
```

#### Scala

```scala
import org.apache.spark.sql.streaming.OutputMode
import org.apache.spark.sql.execution.streaming.RealTimeTrigger

val df1 = spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic1)
      .load()

val df2 = spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic2)
      .load()

df1.union(df2)
      .writeStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("topic", outputTopic)
      .option("checkpointLocation", checkpointLocation)
      .trigger(RealTimeTrigger.apply())
      .outputMode(OutputMode.Update())
      .start()
```

### Kafka source to Lakebase sink

In these examples, you read from a Kafka source and write to a Lakebase database. For all connection options, see [Connect to Lakebase](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/lakebase).

#### Lakebase tables registered with Unity Catalog

The following example uses the Unity Catalog connection method, which automatically manages credentials. The target Lakebase database must be registered with Unity Catalog. See [Register a Lakebase database in Unity Catalog](<../../08_Lakebase_Postgres/register_uc/_index.md>).

##### Python

```python
query = (
    spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", broker_address)
        .option("subscribe", input_topic)
        .option("startingOffsets", "earliest")
        .load()
        .selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)")
        .writeStream
        .outputMode("update")
        .option("checkpointLocation", checkpoint_location)
        .option("upsertkey", "<primary_key>")
        .trigger(realTime="5 minutes")
        .toTable("<catalog>.<schema>.<table>")
)
```

##### Scala

```scala
import org.apache.spark.sql.execution.streaming.RealTimeTrigger

spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic)
      .load()
      .selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)")
      .writeStream
      .outputMode("update")
      .option("checkpointLocation", checkpointLocation)
      .option("upsertkey", "<primary_key>")
      .trigger(RealTimeTrigger.apply())
      .toTable("<catalog>.<schema>.<table>")
```

Replace `<catalog>.<schema>.<table>` with the fully qualified name of the target table, and `<primary_key>` with the primary key column. If the table doesn't exist, the connector creates it using that key.

#### Lakebase tables not registered with Unity Catalog

For Lakebase tables not registered with Unity Catalog, use the `endpoint` and `dbtable` options:

##### Python

```python
query = (
    spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", broker_address)
        .option("subscribe", input_topic)
        .option("startingOffsets", "earliest")
        .load()
        .selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)")
        .writeStream
        .format("postgresql")
        .outputMode("update")
        .option("endpoint", "<project-id>.<branch-id>.<endpoint-id>")
        .option("dbtable", "<schema>.<table>")
        .option("upsertkey", "<primary_key>")
        .option("checkpointLocation", checkpoint_location)
        .trigger(realTime="5 minutes")
        .start()
)
```

##### Scala

```scala
import org.apache.spark.sql.execution.streaming.RealTimeTrigger

spark.readStream
      .format("kafka")
      .option("kafka.bootstrap.servers", brokerAddress)
      .option("subscribe", inputTopic)
      .load()
      .selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)")
      .writeStream
      .format("postgresql")
      .outputMode("update")
      .option("endpoint", "<project-id>.<branch-id>.<endpoint-id>")
      .option("dbtable", "<schema>.<table>")
      .option("upsertkey", "<primary_key>")
      .option("checkpointLocation", checkpointLocation)
      .trigger(RealTimeTrigger.apply())
      .start()
```

Replace `<catalog>.<schema>.<table>` with the fully qualified name of the target table, and `<primary_key>` with the primary key column.

See [Lakebase tables not registered with Unity Catalog](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/lakebase#lakebase-no-uc) for all available options.
