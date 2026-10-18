---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/orc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/orc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write ORC files

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/orc)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read and write Apache ORC files in Azure Databricks using the DataFrame API or SQL, including schema specification, partitioning, and write compression.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/orc](https://learn.microsoft.com/en-us/azure/databricks/query/formats/orc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Apache ORC](https://orc.apache.org/) is a columnar file format optimized for large-scale analytical workloads. It uses built-in indexes and statistics to skip irrelevant data during reads. Azure Databricks supports ORC for both reading and writing with Apache Spark, including schema specification, partitioning, and write compression.

## Prerequisites

Azure Databricks does not require additional configuration to use ORC files. However, to stream ORC files, you need [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

## Options

Use the `.option()` and `.options()` methods of `DataFrameReader` and `DataFrameWriter` to configure ORC data sources. For a complete list of supported options, see [`DataFrameReader` ORC options](<../22_Apache_Spark/api_options/_index.md>) and [`DataFrameWriter` ORC options](<../22_Apache_Spark/api_options/_index.md>).

## Usage

The following examples use the [Wanderbricks](<wanderbricks_dataset.md>) sample dataset to demonstrate reading and writing ORC files using the Spark DataFrame API and SQL.

### Read and write ORC files

#### Python

```python
# Write wanderbricks reviews to ORC format
df = spark.read.table("samples.wanderbricks.reviews")
df.write.format("orc").save("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")

# Read an ORC file into a DataFrame
df = spark.read.format("orc").load("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")
display(df)

# Write with overwrite mode
df.write.format("orc").mode("overwrite").save("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")
```

#### Scala

```scala
// Write wanderbricks reviews to ORC format
val reviews = spark.read.table("samples.wanderbricks.reviews")
reviews.write.format("orc").save("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")

// Read an ORC file into a DataFrame
val df = spark.read.format("orc").load("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")
df.show()

// Write with overwrite mode
df.write.format("orc").mode("overwrite").save("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")
```

#### SQL

```sql
-- Write wanderbricks reviews to ORC format
CREATE TABLE reviews_orc
USING ORC
AS SELECT * FROM samples.wanderbricks.reviews;

SELECT * FROM reviews_orc;
```

### Read ORC files using SQL

Use `read_files` to query ORC files directly from cloud storage using SQL without creating a table.

```sql
SELECT * FROM read_files(
  '/Volumes/<catalog>/<schema>/<volume>/reviews_orc',
  format => 'orc'
)
```

### Specify a schema

Specify a schema when reading ORC files to avoid the overhead of schema inference. For example, define a schema with `review_id`, `rating`, and `comment` fields and read `reviews_orc` into a DataFrame.

#### Python

```python
from pyspark.sql.types import StructType, StructField, StringType, IntegerType

schema = StructType([
    StructField("review_id", StringType(), True),
    StructField("rating", IntegerType(), True),
    StructField("comment", StringType(), True)
])

df = spark.read.format("orc").schema(schema).load("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")
df.printSchema()
df.show()
```

#### Scala

```scala
import org.apache.spark.sql.types.{StructType, StructField, StringType, IntegerType}

val schema = StructType(Array(
  StructField("review_id", StringType, nullable = true),
  StructField("rating", IntegerType, nullable = true),
  StructField("comment", StringType, nullable = true)
))

val df = spark.read.format("orc").schema(schema).load("/Volumes/<catalog>/<schema>/<volume>/reviews_orc")
df.printSchema()
df.show()
```

#### SQL

```sql
-- Create a table with an explicit schema from ORC files
CREATE TABLE reviews_orc (
  review_id STRING,
  rating INT,
  comment STRING
)
USING ORC
OPTIONS (path "/Volumes/<catalog>/<schema>/<volume>/reviews_orc");

SELECT * FROM reviews_orc;
```

### Write partitioned ORC files

Write partitioned ORC files for optimized query performance on large datasets. For example, read `samples.wanderbricks.bookings` and write it to `bookings_orc_partitioned` partitioned by `year` and `month` derived from the `check_in` column.

#### Python

```python
from pyspark.sql.functions import year, month

df = spark.read.table("samples.wanderbricks.bookings")
df_with_parts = df.withColumn("year", year("check_in")).withColumn("month", month("check_in"))
df_with_parts.write.format("orc").partitionBy("year", "month").save("/Volumes/<catalog>/<schema>/<volume>/bookings_orc_partitioned")
```

#### Scala

```scala
import org.apache.spark.sql.functions.{col, month, year}

val bookings = spark.read.table("samples.wanderbricks.bookings")
val bookingsWithParts = bookings.withColumn("year", year(col("check_in"))).withColumn("month", month(col("check_in")))
bookingsWithParts.write.format("orc").partitionBy("year", "month").save("/Volumes/<catalog>/<schema>/<volume>/bookings_orc_partitioned")
```

#### SQL

```sql
-- Write partitioned ORC files by year and month
CREATE TABLE bookings_orc_partitioned
USING ORC
PARTITIONED BY (year, month)
AS SELECT *, year(check_in) AS year, month(check_in) AS month
FROM samples.wanderbricks.bookings;
```

## Additional resources

- [What is Delta Lake in Azure Databricks?](<../21_Tables/delta/_index.md>): If you are migrating from a Hive or Hadoop environment using ORC, Delta Lake is the recommended Databricks-native format. It adds ACID transactions, schema enforcement, time travel, and optimized read performance on top of Parquet-based storage.
- [Read and write Parquet files](<parquet.md>): If your workload requires the broadest ecosystem compatibility outside of Databricks, Parquet is the most widely supported columnar format across query engines and cloud storage tools.
