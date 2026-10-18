---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_batch_udf/01_Requirements_Create_a_Batch_Unity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch Python user-defined functions (UDFs) in Unity Catalog - Requirements + Create a Batch Unity Catalog Python UDF

[← overview](<_index.md>) · [Batch UDFs can accept single or multiple parameters →](<02_Batch_UDFs_can_accept_single_or_mu.md>) · section 1/5 of [Batch Python user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Create Batch Python UDFs in Unity Catalog to process data in pandas batches.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf](https://learn.microsoft.com/en-us/azure/databricks/udf/python-batch-udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

On classic compute, Batch Unity Catalog Python UDFs require Databricks Runtime 16.3 or above. They are also supported on serverless compute and on pro and serverless SQL warehouses.

Additional capabilities have their own compute and version requirements. See [Python UDF feature requirements](<../unity_catalog/_index.md>).

Creating a Batch Unity Catalog Python UDF is similar to creating a regular Unity Catalog UDF, with the following additions:

- `PARAMETER STYLE PANDAS`: This specifies that the UDF processes data in batches using pandas iterators.
- `HANDLER 'handler_function'`: This specifies the handler function that processes the batches.

The following example creates a persistent Batch Python UDF in Unity Catalog. Replace `my_catalog` and `my_schema` with your catalog and schema:

```python
%sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.calculate_bmi_pandas(weight_kg DOUBLE, height_m DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
DETERMINISTIC
PARAMETER STYLE PANDAS
HANDLER 'handler_function'
AS $$
import pandas as pd
from typing import Iterator, Tuple

def handler_function(batch_iter: Iterator[Tuple[pd.Series, pd.Series]]) -> Iterator[pd.Series]:
  for weight_series, height_series in batch_iter:
    yield weight_series / (height_series ** 2)
$$;
```

After registering the UDF, you can call it using SQL or Python:

```sql
SELECT person_id, my_catalog.my_schema.calculate_bmi_pandas(weight_kg, height_m) AS bmi
FROM (
  SELECT 1 AS person_id, CAST(70.0 AS DOUBLE) AS weight_kg, CAST(1.75 AS DOUBLE) AS height_m UNION ALL
  SELECT 2 AS person_id, CAST(80.0 AS DOUBLE) AS weight_kg, CAST(1.80 AS DOUBLE) AS height_m
);
```

### Batch UDF handler function

Batch Unity Catalog Python UDFs require a handler function that processes batches and yields results. You must specify the name of the handler function when you create the UDF by using the `HANDLER` clause.

The handler function does the following:

1. Accepts an iterator argument that iterates over one or more `pandas.Series`. Each `pandas.Series` contains the input parameters of the UDF.
2. Iterates over the generator and processes data.
3. Returns a [generator iterator](https://docs.python.org/3/glossary.html#term-generator-iterator).

Batch Unity Catalog Python UDFs must return the same number of rows as the input. The handler function ensures this by yielding a `pandas.Series` with the same length as the input series for each batch.

### Install custom dependencies

You can extend the functionality of Batch Unity Catalog Python UDFs beyond the Databricks Runtime environment by defining custom dependencies for external libraries.

See [Extend UDFs using custom dependencies](<../unity_catalog/_index.md>).

### Access Unity Catalog secrets

Batch Unity Catalog Python UDFs can access secrets declared in the `SECRETS` clause. You must explicitly set `environment_version` to `6` or above. Direct invocation of a UDF that uses this clause is not supported on dedicated access mode compute. For the column-mask exception, see [Use secret-enabled UDFs in column masks on dedicated compute](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).
