---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_udtf/05_Pass_table_arguments_to_a_UDTF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) - Pass table arguments to a UDTF

[← Yield output rows](<04_Yield_output_rows.md>) · [overview ↑](<_index.md>) · section 5/5 of [Python user-defined table functions (UDTFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to implement Python user-defined table functions on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python UDTFs can accept an input table as an argument in addition to scalar input arguments. A single UDTF can also accept a table argument and multiple scalar arguments.

Then any SQL query can provide an input table using the `TABLE` keyword followed by parentheses
surrounding an appropriate table identifier, like `TABLE(t)`. Alternatively, you can pass a table
subquery, like `TABLE(SELECT a, b, c FROM t)` or
`TABLE(SELECT t1.a, t2.b FROM t1 INNER JOIN t2 USING (key))`.

The input table argument is then represented as a `pyspark.sql.Row` argument to the `eval` method,
with one call to the `eval` method for each row in the input table. You can use standard PySpark
column field annotations to interact with columns in each row. The following example demonstrates
explicitly importing the PySpark `Row` type and then filtering the passed table on the `id` field:

```python
from pyspark.sql.functions import udtf
from pyspark.sql.types import Row

@udtf(returnType="id: int")
class FilterUDTF:
    def eval(self, row: Row):
        if row["id"] > 5:
            yield row["id"],

spark.udtf.register("filter_udtf", FilterUDTF)
```

To query the function, use the `TABLE` SQL keyword:

```sql
SELECT * FROM filter_udtf(TABLE(SELECT * FROM range(10)));
```

```output
+---+
| id|
+---+
|  6|
|  7|
|  8|
|  9|
+---+
```

### Specify a partitioning of the input rows from function calls

When calling a UDTF with a table argument, any SQL query can partition the input table across several UDTF calls based on the values of one or more input table columns.

To specify a partition, use the `PARTITION BY` clause in the function call after the `TABLE` argument.
This guarantees that all input rows with each unique combination of values of the
partitioning columns will get consumed by exactly one instance of the UDTF class.

Note that in addition to simple column references, the `PARTITION BY` clause also accepts arbitrary
expressions based on input table columns. For example, you can specify the `LENGTH` of a
string, extract a month from a date, or concatenate two values.

It is also possible to specify `WITH SINGLE PARTITION` instead of `PARTITION BY` to request only
one partition wherein all input rows must be consumed by exactly one instance of the UDTF class.

Within each partition, you can optionally specify a required ordering of the input rows as the
UDTF's `eval` method consumes them. To do so, provide an `ORDER BY` clause after the
`PARTITION BY` or `WITH SINGLE PARTITION` clause described above.

For example, consider the following UDTF:

```python
from pyspark.sql.functions import udtf
from pyspark.sql.types import Row

@udtf(returnType="a: string, b: int")
class FilterUDTF:
  def __init__(self):
    self.key = ""
    self.max = 0

  def eval(self, row: Row):
    self.key = row["a"]
    self.max = max(self.max, row["b"])

  def terminate(self):
    yield self.key, self.max

spark.udtf.register("filter_udtf", FilterUDTF)
```

You can specify partitioning options when calling the UDTF over the input table in multiple ways:

```sql
-- Create an input table with some example values.
DROP TABLE IF EXISTS values_table;
CREATE TABLE values_table (a STRING, b INT);
INSERT INTO values_table VALUES ('abc', 2), ('abc', 4), ('def', 6), ('def', 8);
SELECT * FROM values_table;
```

```output
+-------+----+
|     a |  b |
+-------+----+
| "abc" | 2  |
| "abc" | 4  |
| "def" | 6  |
| "def" | 8  |
+-------+----+
```

```sql
-- Query the UDTF with the input table as an argument and a directive to partition the input
-- rows such that all rows with each unique value in the `a` column are processed by the same
-- instance of the UDTF class. Within each partition, the rows are ordered by the `b` column.
SELECT * FROM filter_udtf(TABLE(values_table) PARTITION BY a ORDER BY b) ORDER BY 1;
```

```output
+-------+----+
|     a |  b |
+-------+----+
| "abc" | 4  |
| "def" | 8  |
+-------+----+
```

```sql
-- Query the UDTF with the input table as an argument and a directive to partition the input
-- rows such that all rows with each unique result of evaluating the "LENGTH(a)" expression are
-- processed by the same instance of the UDTF class. Within each partition, the rows are ordered
-- by the `b` column.
SELECT * FROM filter_udtf(TABLE(values_table) PARTITION BY LENGTH(a) ORDER BY b) ORDER BY 1;
```

```output
+-------+---+
|     a | b |
+-------+---+
| "def" | 8 |
+-------+---+
```

```sql
-- Query the UDTF with the input table as an argument and a directive to consider all the input
-- rows in one single partition such that exactly one instance of the UDTF class consumes all of
-- the input rows. Within each partition, the rows are ordered by the `b` column.
SELECT * FROM filter_udtf(TABLE(values_table) WITH SINGLE PARTITION ORDER BY b) ORDER BY 1;
```

```output
+-------+----+
|     a |  b |
+-------+----+
| "def" | 8 |
+-------+----+
```

### Specify a partitioning of the input rows from the `analyze` method

Note that for each of the above ways of partitioning the input table when calling UDTFs in SQL queries, there is a corresponding way for the UDTF's `analyze` method to specify the same partitioning method automatically instead.

- Instead of calling a UDTF as `SELECT * FROM udtf(TABLE(t) PARTITION BY a)`, you can update the `analyze` method to set the field `partitionBy=[PartitioningColumn("a")]` and simply call the function using `SELECT * FROM udtf(TABLE(t))`.
- By the same token, instead of specifying `TABLE(t) WITH SINGLE PARTITION ORDER BY b` in the SQL query, you can make `analyze` set the fields `withSinglePartition=true` and `orderBy=[OrderingColumn("b")]` and then just pass `TABLE(t)`.
- Instead of passing `TABLE(SELECT a FROM t)` in the SQL query, you can make `analyze` set `select=[SelectedColumn("a")]` and then just pass `TABLE(t)`.

In the following example, `analyze` returns a constant output schema, selects a subset of columns from the input table, and specifies that the input table is partitioned across several UDTF calls based on the values of the `date` column:

```python
@staticmethod
def analyze(*args) -> AnalyzeResult:
  """
  The input table will be partitioned across several UDTF calls based on the monthly
  values of each `date` column. The rows within each partition will arrive ordered by the `date`
  column. The UDTF will only receive the `date` and `word` columns from the input table.
  """
  from pyspark.sql.functions import (
    AnalyzeResult,
    OrderingColumn,
    PartitioningColumn,
  )

  assert len(args) == 1, "This function accepts one argument only"
  assert args[0].isTable, "Only table arguments are supported"
  return AnalyzeResult(
    schema=StructType()
      .add("month", DateType())
      .add("longest_word", IntegerType()),
    partitionBy=[
      PartitioningColumn("extract(month from date)")],
    orderBy=[
      OrderingColumn("date")],
    select=[
      SelectedColumn("date"),
      SelectedColumn(
        name="length(word)",
        alias="length_word")])
```

## Additional resources

- [Python UDTFs in Unity Catalog](<../udtf_unity_catalog/_index.md>)
- [Unity Catalog governed UDFs overview](<../unity_catalog/_index.md>)
