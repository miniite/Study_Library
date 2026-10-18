---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/avro_dataframe/01_Manually_specified_schema_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write streaming Avro data - Manually specified schema example

[← overview](<_index.md>) · [Example with Schema Registry →](<02_Example_with_Schema_Registry.md>) · section 1/6 of [Read and write streaming Avro data](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use Apache Avro data in Apache Kafka as a source and sink for streaming data in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/avro-dataframe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Similar to [from\_json](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/from_json) and [to\_json](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/to_json), you can use `from_avro` and `to_avro` with any binary column. You can specify the Avro schema manually, as in the following example:

```scala
import org.apache.spark.sql.avro.functions._
import org.apache.avro.SchemaBuilder

// When reading the key and value of a Kafka topic, decode the
// binary (Avro) data into structured data.
// The schema of the resulting DataFrame is: <key: string, value: int>
val df = spark
  .readStream
  .format("kafka")
  .option("kafka.bootstrap.servers", servers)
  .option("subscribe", "t")
  .load()
  .select(
    from_avro($"key", SchemaBuilder.builder().stringType()).as("key"),
    from_avro($"value", SchemaBuilder.builder().intType()).as("value"))

// Convert structured data to binary from string (key column) and
// int (value column) and save to a Kafka topic.
dataDF
  .select(
    to_avro($"key").as("key"),
    to_avro($"value").as("value"))
  .writeStream
  .format("kafka")
  .option("kafka.bootstrap.servers", servers)
  .option("topic", "t")
  .start()
```

## jsonFormatSchema example

You can also specify a schema as a JSON string. For example, if `/tmp/user.avsc` is:

```json
{
  "namespace": "example.avro",
  "type": "record",
  "name": "User",
  "fields": [
    { "name": "name", "type": "string" },
    { "name": "favorite_color", "type": ["string", "null"] }
  ]
}
```

You can create a JSON string:

```python
from pyspark.sql.avro.functions import from_avro, to_avro

jsonFormatSchema = open("/tmp/user.avsc", "r").read()
```

Then use the schema in `from_avro`:

```python
# 1. Decode the Avro data into a struct.
# 2. Filter by column "favorite_color".
# 3. Encode the column "name" in Avro format.

output = df\
  .select(from_avro("value", jsonFormatSchema).alias("user"))\
  .where('user.favorite_color == "red"')\
  .select(to_avro("user.name").alias("value"))
```
