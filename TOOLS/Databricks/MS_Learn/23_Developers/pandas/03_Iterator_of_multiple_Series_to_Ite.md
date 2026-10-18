---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pandas/03_Iterator_of_multiple_Series_to_Ite"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/pandas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# pandas user-defined functions - Iterator of multiple Series to Iterator of Series UDF

[← Iterator of Series to Iterator of Series UDF](<02_Iterator_of_Series_to_Iterator_of.md>) · [Series to scalar UDF →](<04_Series_to_scalar_UDF.md>) · section 3/5 of [pandas user-defined functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to create and use pandas user-defined functions in Python code in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/pandas](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An Iterator of multiple Series to Iterator of Series UDF has similar characteristics and
restrictions as [Iterator of Series to Iterator of Series UDF](#scalar-iterator-udfs). The specified function takes an iterator of batches and
outputs an iterator of batches. It is also useful when the UDF execution requires initializing some
state.

The differences are:

- The underlying Python function takes an iterator of a *tuple* of pandas Series.
- The wrapped pandas UDF takes *multiple* Spark columns as an input.

You specify the type hints as `Iterator[Tuple[pandas.Series, ...]]` -> `Iterator[pandas.Series]`.

```python
from typing import Iterator, Tuple
import pandas as pd

from pyspark.sql.functions import col, pandas_udf, struct

pdf = pd.DataFrame([1, 2, 3], columns=["x"])
df = spark.createDataFrame(pdf)

@pandas_udf("long")
def multiply_two_cols(
        iterator: Iterator[Tuple[pd.Series, pd.Series]]) -> Iterator[pd.Series]:
    for a, b in iterator:
        yield a * b

df.select(multiply_two_cols("x", "x")).show()
# +-----------------------+
# |multiply_two_cols(x, x)|
# +-----------------------+
# |                      1|
# |                      4|
# |                      9|
# +-----------------------+
```
