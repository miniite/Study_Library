---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pandas/01_Series_to_Series_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/pandas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# pandas user-defined functions - Series to Series UDF

[← overview](<_index.md>) · [Iterator of Series to Iterator of Series UDF →](<02_Iterator_of_Series_to_Iterator_of.md>) · section 1/5 of [pandas user-defined functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to create and use pandas user-defined functions in Python code in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/pandas](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You use a Series to Series pandas UDF to vectorize scalar operations.
You can use them with APIs such as `select` and `withColumn`.

The Python function must accept a pandas Series as an input and return a pandas Series of the same length. Specify these types using Python type hints. Spark runs a pandas UDF by splitting the data into batches of rows, calling the function for each batch, and then concatenating the results.

The following example shows how to create a pandas UDF that computes the product of 2 columns.

```python
import pandas as pd
from pyspark.sql.functions import col, pandas_udf
from pyspark.sql.types import LongType

# Declare the function and create the UDF
def multiply_func(a: pd.Series, b: pd.Series) -> pd.Series:
    return a * b

multiply = pandas_udf(multiply_func, returnType=LongType())

# The function for a pandas_udf should be able to execute with local pandas data
x = pd.Series([1, 2, 3])
print(multiply_func(x, x))
# 0    1
# 1    4
# 2    9
# dtype: int64

# Create a Spark DataFrame, 'spark' is an existing SparkSession
df = spark.createDataFrame(pd.DataFrame(x, columns=["x"]))

# Execute function as a Spark vectorized UDF
df.select(multiply(col("x"), col("x"))).show()
# +-------------------+
# |multiply_func(x, x)|
# +-------------------+
# |                  1|
# |                  4|
# |                  9|
# +-------------------+
```
