---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/on_demand_features/02_Create_a_Python_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# On-demand feature computation - Create a Python UDF

[← What are on-demand features? + Workflow](<01_What_are_on_demand_features_Workfl.md>) · [Train a model using on-demand features →](<03_Train_a_model_using_on_demand_feat.md>) · section 2/5 of [On-demand feature computation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Compute on-demand features at inference time in Databricks Feature Store using Python UDFs governed by Unity Catalog, for both training and real-time serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/on-demand-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a Python UDF using SQL or Python code. The following examples create a Python UDF in the catalog `main` and schema `default`.

### Python

To use Python, you must first install the `databricks-sdk[openai]` package. Use `%pip install` as follows:

```python
%pip install unitycatalog-ai[databricks]
dbutils.library.restartPython()
```

Then, use code similar to the following to create a Python UDF:

```
from unitycatalog.ai.core.databricks import DatabricksFunctionClient

client = DatabricksFunctionClient()

CATALOG = "main"
SCHEMA = "default"

def add_numbers(number_1: float, number_2: float) -> float:
  """
  A function that accepts two floating point numbers, adds them,
  and returns the resulting sum as a float.

  Args:
      number_1 (float): The first of the two numbers to add.
      number_2 (float): The second of the two numbers to add.

  Returns:
      float: The sum of the two input numbers.
  """
  return number_1 + number_2

function_info = client.create_python_function(
  func=add_numbers,
  catalog=CATALOG,
  schema=SCHEMA,
  replace=True
)
```

### Databricks SQL

The following code shows how to use Databricks SQL to create a Python UDF:

```
%sql
CREATE OR REPLACE FUNCTION main.default.add_numbers(x INT, y INT)
RETURNS INT
LANGUAGE PYTHON
COMMENT 'add two numbers'
AS $$
def add_numbers(n1: int, n2: int) -> int:
  return n1 + n2

return add_numbers(x, y)
$$
```

After running the code, you can navigate through the three-level namespace in [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>) to view the function definition:

![function in Catalog Explorer](<../../_media/example_feature_func_cb7d85_11a477.png>)

For more details about creating Python UDFs, see [Register a Python UDF to Unity Catalog](<../../23_Developers/unity_catalog/_index.md>) and [the SQL language manual](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function).

### How to handle missing feature values

When a Python UDF depends on the result of a FeatureLookup, the value returned if the requested lookup key is not found depends on the environment. When using `score_batch`, the value returned is `None`. When using online serving, the value returned is `float("nan")`.

The following code is an example of how to handle both cases.

```
%sql
CREATE OR REPLACE FUNCTION square(x INT)
RETURNS INT
LANGUAGE PYTHON AS
$$
import numpy as np
if x is None or np.isnan(x):
  return 0
return x * x
$$
```
