---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_udtf/02_Upgrade_a_session_scoped_UDTF_to_U"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) - Upgrade a session-scoped UDTF to Unity Catalog

[← Basic UDTF syntax](<01_Basic_UDTF_syntax.md>) · [Compute a dynamic schema at function call time →](<03_Compute_a_dynamic_schema_at_functi.md>) · section 2/5 of [Python user-defined table functions (UDTFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to implement Python user-defined table functions on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can upgrade a session-scoped UDTF to Unity Catalog to take advantage of centralized governance and make it easier to securely share and reuse functions across users and teams.

Note

Unity Catalog UDTFs require Databricks Runtime 18 and above. See [Requirements](<../udtf_unity_catalog/01_Requirements_Create_a_UDTF_in_Unit.md#requirements>).

To upgrade a session-scoped UDTF to Unity Catalog, use SQL DDL with the `CREATE OR REPLACE FUNCTION` statement. The following example shows how to convert the `GetSumDiff` UDTF from a session-scoped function to a Unity Catalog function:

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

For more information about Unity Catalog UDTFs, see [Python user-defined table functions (UDTFs) in Unity Catalog](<../udtf_unity_catalog/_index.md>).

## Use Apache Arrow

If your UDTF receives a small amount of data as input but outputs a large table, Databricks
recommends using Apache Arrow. You can enable it by specifying the `useArrow` parameter when
declaring the UDTF:

```python
@udtf(returnType="c1: int, c2: int", useArrow=True)
```

## Variable argument lists - \*args and \*\*kwargs

You can use Python `*args` or `**kwargs` syntax and implement logic to handle an unspecified number of input values.

The following example returns the same result while explicitly checking the input length and types for the arguments:

```python
@udtf(returnType="sum: int, diff: int")
class GetSumDiff:
    def eval(self, *args):
        assert(len(args) == 2)
        assert(isinstance(arg, int) for arg in args)
        x = args[0]
        y = args[1]
        yield x + y, x - y

GetSumDiff(lit(1), lit(2)).show()
```

Here is the same example, but using keyword arguments:

```python
@udtf(returnType="sum: int, diff: int")
class GetSumDiff:
    def eval(self, **kwargs):
        x = kwargs["x"]
        y = kwargs["y"]
        yield x + y, x - y

GetSumDiff(x=lit(1), y=lit(2)).show()
```

## Define a static schema at registration time

The UDTF returns rows with an output schema comprising an ordered sequence of column names and
types. If the UDTF schema should always remain the same for all queries, you can specify a static, fixed
schema after the `@udtf` decorator. It must either be a `StructType`:

```python
StructType().add("c1", StringType())
```

Or a DDL string representing a struct type:

```
c1: string
```
