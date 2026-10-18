---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pandas/02_Iterator_of_Series_to_Iterator_of"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/pandas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# pandas user-defined functions - Iterator of Series to Iterator of Series UDF

[← Series to Series UDF](<01_Series_to_Series_UDF.md>) · [Iterator of multiple Series to Iterator of Series UDF →](<03_Iterator_of_multiple_Series_to_Ite.md>) · section 2/5 of [pandas user-defined functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create and use pandas user-defined functions in Python code in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/pandas](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An iterator UDF is the same as a scalar pandas UDF except:

- The Python function
  - Takes an iterator of batches instead of a single input batch as input.
  - Returns an iterator of output batches instead of a single output batch.
- The length of the entire output in the iterator should be the same as the length of the entire input.
- The wrapped pandas UDF takes a single Spark column as an input.

You should specify the Python type hint as
`Iterator[pandas.Series]` -> `Iterator[pandas.Series]`.

This pandas UDF is useful when the UDF execution requires initializing some state, for example,
loading a machine learning model file to apply inference to every input batch.

The following example shows how to create a pandas UDF with iterator support.

```python
import pandas as pd
from typing import Iterator
from pyspark.sql.functions import col, pandas_udf, struct

pdf = pd.DataFrame([1, 2, 3], columns=["x"])
df = spark.createDataFrame(pdf)

# When the UDF is called with the column,
# the input to the underlying function is an iterator of pd.Series.
@pandas_udf("long")
def plus_one(batch_iter: Iterator[pd.Series]) -> Iterator[pd.Series]:
    for x in batch_iter:
        yield x + 1

df.select(plus_one(col("x"))).show()
# +-----------+
# |plus_one(x)|
# +-----------+
# |          2|
# |          3|
# |          4|
# +-----------+

# In the UDF, you can initialize some state before processing batches.
# Wrap your code with try/finally or use context managers to ensure
# the release of resources at the end.
y = 1  # value captured by the UDF closure

@pandas_udf("long")
def plus_y(batch_iter: Iterator[pd.Series]) -> Iterator[pd.Series]:
    try:
        for x in batch_iter:
            yield x + y
    finally:
        pass  # release resources here, if any

df.select(plus_y(col("x"))).show()
# +---------+
# |plus_y(x)|
# +---------+
# |        2|
# |        3|
# |        4|
# +---------+
```
