---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unity_catalog/07_Environment_isolation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL and Python user-defined functions (UDFs) in Unity Catalog - Environment isolation

[← Share UDFs in Unity Catalog](<06_Share_UDFs_in_Unity_Catalog.md>) · [UDFs for security and compliance →](<08_UDFs_for_security_and_compliance.md>) · section 7/10 of [SQL and Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Create, govern, and share scalar and Batch Python and SQL UDFs in Unity Catalog, with custom dependencies, secrets, and service credentials.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Shared isolation environments require Databricks Runtime 18.1 and above. In earlier versions, all Unity Catalog Python UDFs run in strict isolation mode.

Unity Catalog Python UDFs with the same owner and session can share an isolation environment by default. This improves performance and reduces memory usage by reducing the number of separate environments that must be launched.

### Strict isolation

To verify a UDF always runs in its own, fully isolated environment, add the `STRICT ISOLATION` characteristic clause.

Most UDFs don't need strict isolation. Standard data processing UDFs benefit from the default shared isolation environment and run faster with lower memory consumption.

Add the `STRICT ISOLATION` characteristic clause to UDFs that:

- Run input as code using `eval()`, `exec()`, or similar functions.
- Write files to the local file system.
- Modify global variables or system state.
- Access or modify environment variables.

The following code shows an example of a UDF that must be run using `STRICT ISOLATION`. This UDF runs arbitrary Python code, so it might alter the system state, access environment variables, or write to the local file system. Using the `STRICT ISOLATION` clause helps prevent interference or data leaks across UDFs.

```sql
CREATE OR REPLACE TEMPORARY FUNCTION run_python_snippet(python_code STRING)
RETURNS STRING
LANGUAGE PYTHON
STRICT ISOLATION
AS $$
import sys
from io import StringIO

# Capture standard output and error streams
captured_output = StringIO()
captured_errors = StringIO()
sys.stdout = captured_output
sys.stderr = captured_errors

try:
    # Execute the user-provided Python code in an empty namespace
    exec(python_code, {})
except SyntaxError:
    # Retry with escaped characters decoded (for cases like "\n")
    def decode_code(raw_code):
        return raw_code.encode('utf-8').decode('unicode_escape')
    python_code = decode_code(python_code)
    exec(python_code, {})

# Return everything printed to stdout and stderr
return captured_output.getvalue() + captured_errors.getvalue()
$$
```

### Set `DETERMINISTIC` if your function produces consistent results

Add `DETERMINISTIC` to your function definition if it produces the same outputs for the same inputs. This allows query optimizations to improve performance.

By default, Azure Databricks treats Batch Unity Catalog Python UDFs as non-deterministic unless you explicitly declare otherwise. Examples of non-deterministic functions include generating random values, accessing current times or dates, or making external API calls.

See [CREATE FUNCTION (SQL, Python, Scala, and Java)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function)

## UDFs for agent tools

AI agents can use Unity Catalog UDFs as tools to perform tasks and run custom logic.

See [Create agent tools using Unity Catalog functions](<../../13_Develop_agents/create_custom_tool/_index.md>).

## UDFs for accessing external APIs

You can use UDFs to access external APIs from SQL. The following example uses the Python `requests` library to make an HTTP request.

Note

Python UDFs allow TCP/UDP network traffic over ports 80, 443, and 53 when using serverless compute or compute configured with standard access mode.

```sql
CREATE FUNCTION my_catalog.my_schema.get_food_calories(food_name STRING)
RETURNS DOUBLE
LANGUAGE PYTHON
AS $$
import requests

api_url = f"https://example-food-api.com/nutrition?food={food_name}"
response = requests.get(api_url)

if response.status_code == 200:
   data = response.json()
   # Assume the API returns a JSON object with a 'calories' field
   calories = data.get('calories', 0)
   return calories
else:
   return None  # API request failed

$$;
```
