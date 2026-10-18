---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_udtf/03_Compute_a_dynamic_schema_at_functi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) - Compute a dynamic schema at function call time

[← Upgrade a session-scoped UDTF to Unity Catalog](<02_Upgrade_a_session_scoped_UDTF_to_U.md>) · [Yield output rows →](<04_Yield_output_rows.md>) · section 3/5 of [Python user-defined table functions (UDTFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to implement Python user-defined table functions on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

UDTFs can also compute the output schema programmatically for each call depending on the values of the input arguments. To do this, define a static method called `analyze` that accepts zero or more parameters that correspond to the arguments provided to the specific UDTF call.

Each argument of the `analyze` method is an instance of the `AnalyzeArgument` class which contains the following fields:

| `AnalyzeArgument` class field | Description |
| --- | --- |
| `dataType` | The type of the input argument as a `DataType`. For input table arguments, this is a `StructType` representing the table's columns. |
| `value` | The value of the input argument as an `Optional[Any]`. This is `None` for table arguments or literal scalar arguments that are not constant. |
| `isTable` | Whether the input argument is a table as a `BooleanType`. |
| `isConstantExpression` | Whether the input argument is a constant-foldable expression as a `BooleanType`. |

The `analyze` method returns an instance of the `AnalyzeResult` class, which includes the result table's schema as a `StructType` plus some optional fields. If the UDTF accepts an input table argument, then the `AnalyzeResult` can also include a requested way to partition and order the rows of the input table across several UDTF calls, as described later.

| `AnalyzeResult` class field | Description |
| --- | --- |
| `schema` | The schema of the result table as a `StructType`. |
| `withSinglePartition` | Whether to send all input rows to the same UDTF class instance as a `BooleanType`. |
| `partitionBy` | If set to non-empty, all rows with each unique combination of values of the partitioning expressions are consumed by a separate instance of the UDTF class. |
| `orderBy` | If set to non-empty, this specifies an ordering of rows within each partition. |
| `select` | If set to non-empty, this is a sequence of expressions that the UDTF is specifying for Catalyst to evaluate against the columns in the input TABLE argument. The UDTF receives one input attribute for each name in the list in the order they are listed. |

This `analyze` example returns one output column for each word in the input string argument.

```python
from pyspark.sql.functions import lit, udtf
from pyspark.sql.types import StructType, IntegerType
from pyspark.sql.udtf import AnalyzeArgument, AnalyzeResult

@udtf
class MyUDTF:
  @staticmethod
  def analyze(text: AnalyzeArgument) -> AnalyzeResult:
    schema = StructType()
    for index, word in enumerate(sorted(list(set(text.value.split(" "))))):
      schema = schema.add(f"word_{index}", IntegerType())
    return AnalyzeResult(schema=schema)

  def eval(self, text: str):
    counts = {}
    for word in text.split(" "):
      if word not in counts:
            counts[word] = 0
      counts[word] += 1
    result = []
    for word in sorted(list(set(text.split(" ")))):
      result.append(counts[word])
    yield result

MyUDTF(lit("hello world")).columns
```

```output
['word_0', 'word_1']
```

### Forward state to future `eval` calls

The `analyze` method can serve as a convenient place to perform initialization and then forward the results to future `eval` method invocations for the same UDTF call.

To do so, create a subclass of `AnalyzeResult` and return an instance of the subclass from the `analyze` method.
Then, add an additional argument to the `__init__` method to accept that instance.

This `analyze` example returns a constant output schema, but adds custom information in the result metadata to be consumed by future `__init__` method calls:

```python
from dataclasses import dataclass
from pyspark.sql.functions import lit, udtf
from pyspark.sql.types import IntegerType, Row, StringType, StructType
from pyspark.sql.udtf import AnalyzeArgument, AnalyzeResult

@dataclass
class AnalyzeResultWithBuffer(AnalyzeResult):
    buffer: str = ""

@udtf
class TestUDTF:
  def __init__(self, analyze_result=None):
    self._total = 0
    if analyze_result is not None:
      self._buffer = analyze_result.buffer
    else:
      self._buffer = ""

  @staticmethod
  def analyze(argument, _) -> AnalyzeResult:
    if (
      argument.value is None
      or argument.isTable
      or not isinstance(argument.value, str)
      or len(argument.value) == 0
    ):
      raise Exception("The first argument must be a non-empty string")
    assert argument.dataType == StringType()
    assert not argument.isTable
    return AnalyzeResultWithBuffer(
      schema=StructType()
        .add("total", IntegerType())
        .add("buffer", StringType()),
      withSinglePartition=True,
      buffer=argument.value,
    )

  def eval(self, argument, row: Row):
    self._total += 1

  def terminate(self):
    yield self._total, self._buffer

spark.udtf.register("test_udtf", TestUDTF)

spark.sql(
  """
  WITH t AS (
    SELECT id FROM range(1, 21)
  )
  SELECT total, buffer
  FROM test_udtf("abc", TABLE(t))
  """
).show()
```

```output
+-------+-------+
| count | buffer|
+-------+-------+
|    20 |  "abc"|
+-------+-------+
```
