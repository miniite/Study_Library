---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_batch_udf/03_Environment_isolation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch Python user-defined functions (UDFs) in Unity Catalog - Environment isolation

[← Batch UDFs can accept single or multiple parameters](<02_Batch_UDFs_can_accept_single_or_mu.md>) · [Service credentials in Batch Unity Catalog Python UDFs →](<04_Service_credentials_in_Batch_Unity.md>) · section 3/5 of [Batch Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Create Batch Python UDFs in Unity Catalog to process data in pandas batches.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Shared isolation environments require Databricks Runtime 17.1 and above. In earlier versions, all Batch Unity Catalog Python UDFs run in strict isolation mode.

Batch Unity Catalog Python UDFs with the same owner and session can share an isolation environment by default. This can improve performance and reduce memory usage by reducing the number of separate environments that need to be launched.

### Strict isolation

To ensure a UDF always runs in its own, fully isolated environment, add the `STRICT ISOLATION` characteristic clause.

Most UDFs don't need strict isolation. Standard data processing UDFs benefit from the default shared isolation environment and run faster with lower memory consumption.

Add the `STRICT ISOLATION` characteristic clause to UDFs that:

- Run input as code using `eval()`, `exec()`, or similar functions
- Write files to the local file system
- Modify global variables or system state
- Modify environment variables

The following example shows a UDF that executes input as code and requires strict isolation:

```sql
CREATE OR REPLACE TEMPORARY FUNCTION eval_string(input STRING)
RETURNS STRING
LANGUAGE PYTHON
PARAMETER STYLE PANDAS
HANDLER 'handler_func'
STRICT ISOLATION
AS $$
import pandas as pd
from typing import Iterator

def handler_func(batch_iter: Iterator[pd.Series]) -> Iterator[pd.Series]:
  for code_series in batch_iter:
    def eval_func(code):
      try:
        return str(eval(code))
      except Exception as e:
        return f"Error: {e}"
    yield code_series.apply(eval_func)
$$;
```
