---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_udtf/01_Basic_UDTF_syntax"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) - Basic UDTF syntax

[← overview](<_index.md>) · [Upgrade a session-scoped UDTF to Unity Catalog →](<02_Upgrade_a_session_scoped_UDTF_to_U.md>) · section 1/5 of [Python user-defined table functions (UDTFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to implement Python user-defined table functions on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apache Spark implements Python UDTFs as Python classes with a mandatory `eval` method that uses `yield` to
emit output rows.

To use your class as a UDTF, you must import the PySpark `udtf` function. Databricks recommends
using this function as a decorator and explicitly specifying field names and types using the
`returnType` option (unless the class defines an `analyze` method as described in a later section).

The following UDTF creates a table using a fixed list of two integer arguments:

```python
from pyspark.sql.functions import lit, udtf

@udtf(returnType="sum: int, diff: int")
class GetSumDiff:
    def eval(self, x: int, y: int):
        yield x + y, x - y

GetSumDiff(lit(1), lit(2)).show()
```

```output
+----+-----+
| sum| diff|
+----+-----+
|   3|   -1|
+----+-----+
```

## Register a UDTF

To register a session-scoped UDTF for use in SQL queries, use `spark.udtf.register()`. Provide a name for the SQL function and the Python UDTF class.

```python
spark.udtf.register("get_sum_diff", GetSumDiff)
```

## Call a registered UDTF

Once registered, you can use the UDTF in SQL using either the `%sql` magic command or `spark.sql()`
function:

```python
spark.udtf.register("get_sum_diff", GetSumDiff)
spark.sql("SELECT * FROM get_sum_diff(1,2);").show()
```

```python
%sql
SELECT * FROM get_sum_diff(1,2);
```

## Generate files with a UDTF

A UDTF can take a [`FILE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/file-type) as input and yield one or more new `FILE` values, such as when splitting a video into frames. For a complete video-frame-extraction example, see [Generate multiple files with a table UDF (UDTF)](<../../06_Data_guides/file_udfs/_index.md>).
