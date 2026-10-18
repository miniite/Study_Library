---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/avro_dataframe/02_Example_with_Schema_Registry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write streaming Avro data - Example with Schema Registry

[← Manually specified schema example](<01_Manually_specified_schema_example.md>) · [Authenticate to an external Confluent Schema Registry →](<03_Authenticate_to_an_external_Conflu.md>) · section 2/6 of [Read and write streaming Avro data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use Apache Avro data in Apache Kafka as a source and sink for streaming data in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your cluster has a Schema Registry service, `from_avro` can work with it so that you don't need to specify the Avro schema manually.

The following example demonstrates reading a Kafka topic “t”, assuming the key and value are already registered in Schema Registry as subjects “t-key” and “t-value” of types `STRING` and `INT`:

```scala
import org.apache.spark.sql.avro.functions._

val schemaRegistryAddr = "https://myhost:8081"
val df = spark
  .readStream
  .format("kafka")
  .option("kafka.bootstrap.servers", servers)
  .option("subscribe", "t")
  .load()
  .select(
    from_avro(data = $"key", subject = "t-key", schemaRegistryAddress = schemaRegistryAddr).as("key"),
    from_avro(data = $"value", subject = "t-value", schemaRegistryAddress = schemaRegistryAddr).as("value"))
```

For `to_avro`, the default output Avro schema might not match the schema of the target subject in the Schema Registry service for the following reasons:

- The mapping from Spark SQL type to Avro schema is not one-to-one. See the [Avro Files](https://spark.apache.org/docs/latest/sql-data-sources-avro.html) documentation.
- If the converted output Avro schema is of record type, the record name is `topLevelRecord` and there is no namespace by default.

If the default output schema of `to_avro` matches the schema of the target subject, you can do the following:

```scala
// The converted data is saved to Kafka as a Kafka topic "t".
dataDF
  .select(
    to_avro($"key", lit("t-key"), schemaRegistryAddr).as("key"),
    to_avro($"value", lit("t-value"), schemaRegistryAddr).as("value"))
.writeStream
.format("kafka")
.option("kafka.bootstrap.servers", servers)
.option("topic", "t")
.start()
```

Otherwise, you must provide the schema of the target subject in the `to_avro` function:

```scala
// The Avro schema of subject "t-value" in JSON string format.
val avroSchema = ...
// The converted data is saved to Kafka as a Kafka topic "t".
dataDF
  .select(
    to_avro($"key", lit("t-key"), schemaRegistryAddr).as("key"),
    to_avro($"value", lit("t-value"), schemaRegistryAddr, avroSchema).as("value"))
.writeStream
.format("kafka")
.option("kafka.bootstrap.servers", servers)
.option("topic", "t")
.start()
```
