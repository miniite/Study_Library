---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pandas/04_Series_to_scalar_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/pandas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# pandas user-defined functions - Series to scalar UDF

[← Iterator of multiple Series to Iterator of Series UDF](<03_Iterator_of_multiple_Series_to_Ite.md>) · [Usage →](<05_Usage.md>) · section 4/5 of [pandas user-defined functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to create and use pandas user-defined functions in Python code in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/pandas](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Series to scalar pandas UDFs are similar to Spark aggregate functions.
A Series to scalar pandas UDF defines an aggregation from one or more
pandas Series to a scalar value, where each pandas Series represents a Spark column.
You use a Series to scalar pandas UDF with APIs such as `select`, `withColumn`, `groupBy.agg`, and
[pyspark.sql.Window](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/window).

You express the type hint as `pandas.Series, ...` -> `Any`. The return type should be a
primitive data type, and the returned scalar can be either a Python primitive type, for example,
`int` or `float` or a NumPy data type such as `numpy.int64` or `numpy.float64`. `Any` should ideally
be a specific scalar type.

This type of UDF *does not* support partial aggregation and all data for each group is loaded into memory.

The following example shows how to use this type of UDF to compute mean with `select`, `groupBy`, and `window` operations:

```python
import pandas as pd
from pyspark.sql.functions import pandas_udf
from pyspark.sql import Window

df = spark.createDataFrame(
    [(1, 1.0), (1, 2.0), (2, 3.0), (2, 5.0), (2, 10.0)],
    ("id", "v"))

# Declare the function and create the UDF
@pandas_udf("double")
def mean_udf(v: pd.Series) -> float:
    return v.mean()

df.select(mean_udf(df['v'])).show()
# +-----------+
# |mean_udf(v)|
# +-----------+
# |        4.2|
# +-----------+

df.groupby("id").agg(mean_udf(df['v'])).show()
# +---+-----------+
# | id|mean_udf(v)|
# +---+-----------+
# |  1|        1.5|
# |  2|        6.0|
# +---+-----------+

w = Window \
    .partitionBy('id') \
    .rowsBetween(Window.unboundedPreceding, Window.unboundedFollowing)
df.withColumn('mean_v', mean_udf(df['v']).over(w)).show()
# +---+----+------+
# | id|   v|mean_v|
# +---+----+------+
# |  1| 1.0|   1.5|
# |  1| 2.0|   1.5|
# |  2| 3.0|   6.0|
# |  2| 5.0|   6.0|
# |  2|10.0|   6.0|
# +---+----+------+
```

For detailed usage, see [pyspark.sql.functions.pandas\_udf](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/functions/pandas_udf).
