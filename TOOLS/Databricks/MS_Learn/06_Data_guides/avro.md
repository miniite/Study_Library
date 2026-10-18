---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/avro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/avro"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write Avro files

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/avro)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read and write data to Avro files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/avro](https://learn.microsoft.com/en-us/azure/databricks/query/formats/avro); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Apache Avro](https://avro.apache.org/) is a row-based data serialization format that provides rich data structures and a compact, fast binary encoding. Azure Databricks users most commonly encounter it when ingesting data from event streaming systems such as Apache Kafka and Google Pub/Sub, where Avro is the dominant serialization format. Azure Databricks supports Avro for both reading and writing with Apache Spark, including automatic schema conversion between Avro and Spark SQL types, partitioning, compression, and custom record names.

If you're reading Avro-encoded records from Apache Kafka or another message bus rather than from files, see [Read and write streaming Avro data](<avro_dataframe/_index.md>), which covers the `from_avro` and `to_avro` functions used for streaming deserialization.

## Prerequisites

Azure Databricks does not require additional configuration to use Avro files. However, to stream Avro files, you need [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

## Options

Use the `.option()` and `.options()` methods of `DataFrameReader` and `DataFrameWriter` to configure Avro data sources. For a complete list of supported options, see [`DataFrameReader` Avro options](<../22_Apache_Spark/api_options/_index.md>) and [`DataFrameWriter` Avro options](<../22_Apache_Spark/api_options/_index.md>).

## Usage

The following examples use the [Wanderbricks dataset](<wanderbricks_dataset.md>) to demonstrate reading and writing Avro files using the Spark DataFrame API and SQL.

### Read Avro files using SQL

To query Avro files without registering a table, use `read_files`. Unity Catalog permissions on the external location apply automatically.

```sql
SELECT * FROM read_files(
  '/Volumes/<catalog>/<schema>/<volume>/reviews_avro',
  format => 'avro'
)
```

### Read and write Avro files

Use the Apache Spark DataFrame API when you need to read or write Avro files for a downstream system, apply transformations before loading, or control options such as partitioning and schema at write time.

The following examples use the [Wanderbricks](<wanderbricks_dataset.md>) sample dataset.

#### Python

```python
from pyspark.sql.functions import year, month

# Write wanderbricks reviews to Avro format
df = spark.read.table("samples.wanderbricks.reviews")
df.write.format("avro").save("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")

# Read an Avro file into a DataFrame
df = spark.read.format("avro").load("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")
display(df)

# Write with overwrite mode
df.write.format("avro").mode("overwrite").save("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")

# Read using a custom Avro schema to select specific fields
avro_schema = """
{
  "type": "record",
  "name": "Review",
  "fields": [
    {"name": "review_id", "type": "string"},
    {"name": "rating", "type": "int"},
    {"name": "comment", "type": ["null", "string"]}
  ]
}
"""
df = spark.read.format("avro").option("avroSchema", avro_schema).load("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")

# Write partitioned Avro files by year and month
df = spark.read.table("samples.wanderbricks.bookings")
df_with_parts = df.withColumn("year", year("check_in")).withColumn("month", month("check_in"))
df_with_parts.write.format("avro").partitionBy("year", "month").save("/Volumes/<catalog>/<schema>/<volume>/bookings_avro_partitioned")

# Write with a custom record name and namespace for Schema Registry compatibility
df = spark.read.table("samples.wanderbricks.reviews")
df.write.format("avro").options(
  recordName="Review",
  recordNamespace="com.wanderbricks"
).save("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")
```

#### Scala

```scala
import org.apache.spark.sql.functions.{col, month, year}

// Write wanderbricks reviews to Avro format
val reviews = spark.read.table("samples.wanderbricks.reviews")
reviews.write.format("avro").save("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")

// Read an Avro file into a DataFrame
val df = spark.read.format("avro").load("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")
df.show()

// Write with overwrite mode
df.write.format("avro").mode("overwrite").save("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")

// Read using a custom Avro schema to select specific fields
val avroSchema = """
{
  "type": "record",
  "name": "Review",
  "fields": [
    {"name": "review_id", "type": "string"},
    {"name": "rating", "type": "int"},
    {"name": "comment", "type": ["null", "string"]}
  ]
}
"""
val filtered = spark.read.format("avro").option("avroSchema", avroSchema).load("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")

// Write partitioned Avro files by year and month
val bookings = spark.read.table("samples.wanderbricks.bookings")
val bookingsWithParts = bookings.withColumn("year", year(col("check_in"))).withColumn("month", month(col("check_in")))
bookingsWithParts.write.format("avro").partitionBy("year", "month").save("/Volumes/<catalog>/<schema>/<volume>/bookings_avro_partitioned")

// Write with a custom record name and namespace for Schema Registry compatibility
reviews.write.format("avro").options(Map(
  "recordName" -> "Review",
  "recordNamespace" -> "com.wanderbricks"
)).save("/Volumes/<catalog>/<schema>/<volume>/reviews_avro")
```

#### SQL

```sql
-- Write wanderbricks reviews to Avro format
CREATE TABLE reviews_avro
USING AVRO
AS SELECT * FROM samples.wanderbricks.reviews;

-- Write partitioned Avro files by year and month
CREATE TABLE bookings_avro_partitioned
USING AVRO
PARTITIONED BY (year, month)
AS SELECT *, year(check_in) AS year, month(check_in) AS month
FROM samples.wanderbricks.bookings;

SELECT * FROM bookings_avro_partitioned;
```

## Additional resources

- [Read and write Parquet files](<parquet.md>): If your workload is primarily analytical and read-heavy rather than streaming or write-heavy, Parquet's columnar layout offers more efficient query performance than Avro's row-based storage.
