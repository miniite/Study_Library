---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udtf_unity_catalog/04_Environment_isolation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Python user-defined table functions (UDTFs) in Unity Catalog - Environment isolation

[← Compute a dynamic output schema (polymorphic UDTFs)](<03_Compute_a_dynamic_output_schema_po.md>) · [Practical examples - Example: Re-implementing `explode` →](<05_Practical_examples_Example_Re_impl.md>) · section 4/11 of [Python user-defined table functions (UDTFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to register Python user-defined table functions (UDTFs) in Unity Catalog on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/udf/udtf-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Shared isolation environments require Databricks Runtime 17.2 and above. In earlier versions, all Unity Catalog Python UDTFs run in strict isolation mode.

Unity Catalog Python UDTFs with the same owner and session can share an isolation environment by default. This improves performance and reduces memory usage by reducing the number of separate environments that need to be launched.

### Strict isolation

To ensure a UDTF always runs in its own, fully isolated environment, add the `STRICT ISOLATION` characteristic clause.

Most UDTFs don't need strict isolation. Standard data processing UDTFs benefit from the default shared isolation environment and run faster with lower memory consumption.

Add the `STRICT ISOLATION` characteristic clause to UDTFs that:

- Run input as code using `eval()`, `exec()`, or similar functions.
- Write files to the local file system.
- Modify global variables or system state.
- Access or modify environment variables.

The following UDTF example sets a custom environment variable, reads the variable back, and multiplies a set of numbers using the variable. Because the UDTF mutates the process environment, run it in `STRICT ISOLATION`. Otherwise, it could leak or override environment variables for other UDFs/UDTFs in the same environment, causing incorrect behavior.

```sql
CREATE OR REPLACE TEMPORARY FUNCTION multiply_numbers(factor STRING)
RETURNS TABLE (original INT, scaled INT)
LANGUAGE PYTHON
STRICT ISOLATION
HANDLER 'Multiplier'
AS $$
import os

class Multiplier:
    def eval(self, factor: str):
        # Save the factor as an environment variable
        os.environ["FACTOR"] = factor

        # Read it back and convert it to a number
        scale = int(os.getenv("FACTOR", "1"))

        # Multiply 0 through 4 by the factor
        for i in range(5):
            yield (i, i * scale)
$$;

SELECT * FROM multiply_numbers("3");
```

## Set `DETERMINISTIC` if your function produces consistent results

Add `DETERMINISTIC` to your function definition if it produces the same outputs for the same inputs. This allows query optimizations to improve performance.

By default, Batch Unity Catalog Python UDTFs are assumed to be non-deterministic unless explicitly declared. Examples of non-deterministic functions include: generating random values, accessing current times or dates, or making external API calls.

See [CREATE FUNCTION (SQL, Python, Scala, and Java)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function).
