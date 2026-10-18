---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf/01_When_to_use_a_UDF_vs_Apache_Spark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are user-defined functions (UDFs)? - When to use a UDF vs. Apache Spark function? + Understand UDF types

[← overview](<_index.md>) · [Unity Catalog governed vs. session scoped UDFs →](<02_Unity_Catalog_governed_vs_session.md>) · section 1/3 of [What are user-defined functions (UDFs)?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about user-defined functions supported by Azure Databricks and their strengths and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/](https://learn.microsoft.com/en-us/azure/databricks/udf/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use a UDF vs. Apache Spark function?

Use UDFs for logic that is difficult to express with built-in Apache Spark functions. Built-in Apache Spark functions are optimized for distributed processing and offer better performance at scale. For more information, see [Functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions).

Databricks recommends UDFs for ad hoc queries, manual data cleaning, exploratory data analysis, and operations on small to medium-sized datasets. Common use cases for UDFs include data encryption, decryption, hashing, JSON parsing, and validation.

Use Apache Spark methods for operations on large datasets and any workloads that run regularly or continuously, including ETL jobs and streaming operations.

Select a UDF type from the following tabs to see a description, example, and a link to learn more.

### Scalar UDF

Scalar UDFs operate on a single row and return a single result value for each row. They can be Unity Catalog governed or session-scoped.

The following example uses a scalar UDF to calculate the length of each name in a `name` column and add the value in a new column `name_length`.

```
+-------+-------+
| name  | score |
+-------+-------+
| alice |  10.0 |
| bob   |  20.0 |
| carol |  30.0 |
| dave  |  40.0 |
| eve   |  50.0 |
+-------+-------+
```

```sql
-- Create a SQL UDF for name length
CREATE OR REPLACE FUNCTION main.test.get_name_length(name STRING)
RETURNS INT
RETURN LENGTH(name);

-- Use the UDF in a SQL query
SELECT name, main.test.get_name_length(name) AS name_length
FROM your_table;
```

```
+-------+-------+-------------+
| name  | score | name_length |
+-------+-------+-------------+
| alice |  10.0 |      5      |
|  bob  |  20.0 |      3      |
| carol |  30.0 |      5      |
| dave  |  40.0 |      4      |
|  eve  |  50.0 |      3      |
+-------+-------+-------------+
```

To implement this in An Azure Databricks notebook using PySpark:

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import IntegerType

@udf(returnType=IntegerType())
def get_name_length(name):
  return len(name)

df = df.withColumn("name_length", get_name_length(df.name))

# Show the result
display(df)
```

See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../unity_catalog/_index.md>) and [Python scalar user-defined functions (UDFs)](<../python_e51cb7/_index.md>).

### Batch Scalar UDFs

Process data in batches while maintaining 1:1 input/output row parity. This reduces the overhead of row-by-row operations for large-scale data processing. Batch UDFs also maintain state between batches to run more efficiently, reuse resources, and handle complex calculations that need context across data chunks.

They can be Unity Catalog governed or session-scoped.

The following Batch Unity Catalog Python UDF calculates BMI while processing batches of rows:

```
+-------------+-------------+
| weight_kg   | height_m    |
+-------------+-------------+
|      90     |     1.8     |
|      77     |     1.6     |
|      50     |     1.5     |
+-------------+-------------+
```

```python
%sql
CREATE OR REPLACE FUNCTION main.test.calculate_bmi_pandas(weight_kg DOUBLE, height_m DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
PARAMETER STYLE PANDAS
HANDLER 'handler_function'
AS $$
import pandas as pd
from typing import Iterator, Tuple

def handler_function(batch_iter: Iterator[Tuple[pd.Series, pd.Series]]) -> Iterator[pd.Series]:
  for weight_series, height_series in batch_iter:
    yield weight_series / (height_series ** 2)
$$;

select main.test.calculate_bmi_pandas(cast(70 as double), cast(1.8 as double));
```

```
+--------+
|  BMI   |
+--------+
|  27.8  |
|  30.1  |
|  22.2  |
+--------+
```

See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../unity_catalog/_index.md>) and [Batch Python user-defined functions (UDFs) in Unity Catalog](<../python_batch_udf/_index.md>).

### Non-Scalar UDFs

Non-scalar UDFs operate on entire datasets/columns with flexible input/output ratios (1:N or many:many).

Session-scoped batch pandas UDFs can be of the following types:

- Series to Series
- Iterator of Series to Iterator of Series
- Iterator of multiple Series to Iterator of Series
- Series to scalar

The following is an example of a Series to Series pandas UDF.

```python
from pyspark.sql.functions import pandas_udf
import pandas as pd

df = spark.createDataFrame([(70, 1.75), (80, 1.80), (60, 1.65)], ["Weight", "Height"])

@pandas_udf("double")
def calculate_bmi_pandas(weight: pd.Series, height: pd.Series) -> pd.Series:
  return weight / (height ** 2)

df.withColumn("BMI", calculate_bmi_pandas(df["Weight"], df["Height"])).display()
```

See [pandas user-defined functions](<../pandas/_index.md>).

### UDAF

UDAFs operate on multiple rows and return a single aggregated result. UDAFs are session-scoped only.

The following UDAF example aggregates scores by name length.

```python
from pyspark.sql.functions import pandas_udf
from pyspark.sql import SparkSession
import pandas as pd

# Define a pandas UDF for aggregating scores
@pandas_udf("int")
def total_score_udf(scores: pd.Series) -> int:
  return scores.sum()

# Group by name length and aggregate
result_df = (df.groupBy("name_length")
  .agg(total_score_udf(df["score"]).alias("total_score")))

display(result_df)
```

```
+-------------+-------------+
| name_length | total_score |
+-------------+-------------+
|      3      |     70.0    |
|      4      |     40.0    |
|      5      |     40.0    |
+-------------+-------------+
```

See [pandas user-defined functions](<../pandas/_index.md>) for Python and [Scala user-defined aggregate functions (UDAFs)](<../aggregate_scala.md>).

### UDTFs

A UDTF takes one or more input arguments and returns multiple rows (and possibly multiple columns) for each input row. They can be Unity Catalog governed or session-scoped.

The following UDTF creates a table using a fixed list of two integer arguments:

```sql
CREATE OR REPLACE FUNCTION get_sum_diff(x INT, y INT)
RETURNS TABLE (sum INT, diff INT)
LANGUAGE PYTHON
HANDLER 'GetSumDiff'
AS $$
class GetSumDiff:
    def eval(self, x: int, y: int):
        yield x + y, x - y
$$;

SELECT * FROM get_sum_diff(10, 3);
```

```output
+-----+------+
| sum | diff |
+-----+------+
| 13  | 7    |
+-----+------+
```

To implement this in An Azure Databricks notebook using PySpark:

```python
from pyspark.sql.functions import lit, udtf

@udtf(returnType="sum: int, diff: int")
class GetSumDiff:
    def eval(self, x: int, y: int):
        yield x + y, x - y

GetSumDiff(lit(1), lit(2)).show()
```

See [Unity Catalog UDTFs](<../udtf_unity_catalog/_index.md>) and [session-scoped UDTFs](<../python_udtf/_index.md>).
