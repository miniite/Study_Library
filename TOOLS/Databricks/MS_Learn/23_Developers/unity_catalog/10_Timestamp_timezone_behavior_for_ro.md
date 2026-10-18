---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/10_Timestamp_timezone_behavior_for_ro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Timestamp timezone behavior for row-at-a-time inputs

[← Best practices](<09_Best_practices.md>) · [overview ↑](<_index.md>) · section 10/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A `TIMESTAMP` input reaches a row-at-a-time Python UDF as a timezone-naive `datetime` value in UTC. On classic compute, this behavior requires Databricks Runtime 18.1 or above. On serverless compute and on pro and serverless SQL warehouses, explicitly set the UDF's `environment_version` to `6` or above. The `datetime` object does not include timezone metadata in its `tzinfo` attribute.

Batch Unity Catalog Python UDFs receive timestamp inputs in `pandas.Series` objects and do not use this `datetime` mapping.

This change aligns Unity Catalog Python UDFs with Arrow-optimized Python UDFs in Apache Spark.

For example, the following query explicitly sets environment version 6 and the session timezone to UTC:

```sql
SET TIME ZONE 'UTC';

CREATE FUNCTION timezone_udf(date TIMESTAMP)
RETURNS STRING
LANGUAGE PYTHON
ENVIRONMENT (
  environment_version = '6'
)
AS $$
return f"{type(date)} {date} {date.tzinfo}"
$$;

SELECT timezone_udf(TIMESTAMP '2024-10-23 10:30:00');
```

The earlier execution path returns a timezone-aware value in the session timezone. This applies on classic compute before Databricks Runtime 18.1. It also applies on serverless compute and on pro and serverless SQL warehouses when you omit the `ENVIRONMENT` clause, set `environment_version = 'None'`, or select a version earlier than 6. With the session timezone set to UTC, the earlier path produces:

```
<class 'datetime.datetime'> 2024-10-23 10:30:00+00:00 UTC
```

With the definition shown, serverless compute and pro and serverless SQL warehouses use the PySpark-compatible behavior. Classic compute running Databricks Runtime 18.1 or above uses the same behavior when you adjust or omit the `ENVIRONMENT` clause:

```
<class 'datetime.datetime'> 2024-10-23 10:30:00 None
```

This change can affect the clock fields as well as `tzinfo`. For the instant `2024-10-23T10:30:00Z`, the earlier behavior in an `America/Los_Angeles` session produces `2024-10-23 03:30:00-07:00`. The new behavior produces the timezone-naive UTC value `2024-10-23 10:30:00`.

If your UDF relies on timezone information, restore UTC explicitly:

```python
from datetime import timezone

date = date.replace(tzinfo=timezone.utc)
```

Adding UTC timezone information does not restore the previous session-local clock fields. If your logic needs those fields, also convert the aware value to the intended session timezone. For example:

```python
from zoneinfo import ZoneInfo

date = date.astimezone(ZoneInfo("America/Los_Angeles"))
```

## Limitations

- You can define any number of Python functions within a Python UDF, but all must return a scalar value.
- Python functions must handle NULL values independently, and all type mappings must follow Azure Databricks SQL language mappings.
- If you do not specify a catalog or schema, Azure Databricks registers Python UDFs to the current active schema.
- Python UDFs run in a secure, isolated environment and do not have access to file systems or internal services.
- You can call more than five UDFs in a query on classic compute running Databricks Runtime 18.1 or above. On serverless compute and on pro and serverless SQL warehouses, each UDF definition must explicitly set `environment_version` to `6` or above.
