---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_e51cb7/04_Evaluation_order_and_null_checking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python scalar user-defined functions (UDFs) - Evaluation order and null checking

[← Files with UDF](<03_Files_with_UDF.md>) · [Service credentials in Python UDFs →](<05_Service_credentials_in_Python_UDFs.md>) · section 4/6 of [Python scalar user-defined functions (UDFs)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Register and invoke Python scalar UDFs in Azure Databricks, including service credentials, secrets, named handlers, and custom dependencies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python](https://learn.microsoft.com/en-us/azure/databricks/udf/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Spark SQL (including SQL and the DataFrame and Dataset API) does not guarantee the order of
evaluation of subexpressions. In particular, the inputs of an operator or function are not
necessarily evaluated left-to-right or in any other fixed order. For example, logical `AND`
and `OR` expressions do not have left-to-right “short-circuiting” semantics.

Therefore, it is dangerous to rely on the side effects or order of evaluation of Boolean
expressions, and the order of `WHERE` and `HAVING` clauses, since such expressions and clauses can be
reordered during query optimization and planning. Specifically, if a UDF relies on short-circuiting semantics in SQL for null checking, there's no
guarantee that the null check will happen before invoking the UDF. For example,

```python
spark.udf.register("strlen", lambda s: len(s), "int")
spark.sql("select s from test1 where s is not null and strlen(s) > 1") # no guarantee
```

This `WHERE` clause does not guarantee the `strlen` UDF to be invoked after filtering out nulls.

To perform proper null checking, we recommend that you do either of the following:

- Make the UDF itself null-aware and do null checking inside the UDF itself
- Use `IF` or `CASE WHEN` expressions to do the null check and invoke the UDF in a conditional branch

```python
spark.udf.register("strlen_nullsafe", lambda s: len(s) if not s is None else -1, "int")
spark.sql("select s from test1 where s is not null and strlen_nullsafe(s) > 1") # ok
spark.sql("select s from test1 where if(s is not null, strlen(s), null) > 1")   # ok
```

## Access Unity Catalog secrets

To access a Unity Catalog secret from a session-scoped Python UDF, see [Use a secret in a session-scoped Python UDF](<../../26_Security_compliance/unity_catalog_secrets/_index.md>). To access declared secrets from a scalar or Batch Unity Catalog Python UDF, see [Use secrets in a Python UDF](<../unity_catalog/_index.md>).
