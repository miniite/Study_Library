---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/03_Use_a_named_handler_in_a_scalar_Py"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Use a named handler in a scalar Python UDF

[← Creating SQL and Python UDFs in Unity Catalog](<02_Creating_SQL_and_Python_UDFs_in_Un.md>) · [Use secrets in a Python UDF →](<04_Use_secrets_in_a_Python_UDF.md>) · section 3/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On classic compute, named handlers require Databricks Runtime 18.1 or above. On serverless compute and on pro and serverless SQL warehouses, explicitly set the UDF's `environment_version` to `6` or above. The following example uses environment version 6. On classic compute running Databricks Runtime 18.1, omit the `ENVIRONMENT` clause. On later runtime versions, follow the [compatibility recommendations](#classic-environment-versions) if you include the clause.

Use the `HANDLER` clause to name a Python function in the UDF body as the entry point. The named handler accepts the UDF arguments and returns a value that matches the declared return type. Code outside the handler runs when each Python environment initializes the UDF, before the handler processes inputs. Use this code for one-time initialization that can be reused across handler calls.

The following example initializes `greeting_prefix` before defining `greet_handler`, the function that handles UDF inputs:

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.greet(name STRING)
RETURNS STRING
LANGUAGE PYTHON
HANDLER 'greet_handler'
ENVIRONMENT (
  environment_version = '6'
)
AS $$
# Runs once when each Python environment initializes the UDF.
greeting_prefix = "Hello"

def greet_handler(name):
    return f"{greeting_prefix}, {name}!"
$$;
```
