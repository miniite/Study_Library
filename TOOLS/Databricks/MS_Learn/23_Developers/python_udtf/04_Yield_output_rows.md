---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_udtf/04_Yield_output_rows"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) - Yield output rows

[← Compute a dynamic schema at function call time](<03_Compute_a_dynamic_schema_at_functi.md>) · [Pass table arguments to a UDTF →](<05_Pass_table_arguments_to_a_UDTF.md>) · section 4/5 of [Python user-defined table functions (UDTFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to implement Python user-defined table functions on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `eval` method runs once for each row of the input table argument (or just once if no table argument is provided), followed by one invocation of the `terminate` method at the end. Either method outputs zero or more rows that conform to the result schema by yielding tuples, lists, or `pyspark.sql.Row` objects.

This example returns a row by providing a tuple of three elements:

```python
def eval(self, x, y, z):
  yield (x, y, z)
```

You can also omit the parentheses:

```python
def eval(self, x, y, z):
  yield x, y, z
```

Add a trailing comma to return a row with only one column:

```python
def eval(self, x, y, z):
  yield x,
```

You can also yield a `pyspark.sql.Row` object.

```python
def eval(self, x, y, z):
  from pyspark.sql.types import Row
  yield Row(x, y, z)
```

This example yields output rows from the `terminate` method using a Python list. You can store state inside the class from earlier steps in the UDTF evaluation for this purpose.

```python
def terminate(self):
  yield [self.x, self.y, self.z]
```

## Pass scalar arguments to a UDTF

You can pass scalar arguments to a UDTF as constant expressions comprising literal values or functions based on them. For example:

```sql
SELECT * FROM get_sum_diff(1, y => 2)
```
