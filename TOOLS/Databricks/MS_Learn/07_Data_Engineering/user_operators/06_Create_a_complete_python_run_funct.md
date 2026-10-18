---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/06_Create_a_complete_python_run_funct"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Create a complete python-run-function user-defined operator

[← Advanced configurations](<05_Advanced_configurations.md>) · [Create a complete UC user-defined operator →](<07_Create_a_complete_UC_user_defined.md>) · section 6/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following steps walk through creating a `python-run-function` operator from scratch.

### Step 1: Define the logic

Write your `run()` function in a notebook:

```python
from typing import Dict, Any

def run(config: Dict[str, Any], inputs: Dict[str, Any], spark) -> Dict[str, Any]:
    from pyspark.sql import functions as F
    df = inputs["in"]
    result = df.withColumn(config["column_name"], F.current_timestamp())
    return {"out": result}
```

### Step 2: Test the function

Test the function interactively with sample data:

```python
test_df = spark.createDataFrame(
    [("Alice", 100), ("Bob", 200)],
    ["name", "amount"]
)

result = run(
    config={"column_name": "processed_at"},
    inputs={"in": test_df},
    spark=spark
)

result["out"].show()
```

### Step 3: Create the YAML configuration

Define the operator metadata, configuration fields, and ports in a YAML file:

```yaml
schema: user-defined-operator-v0.1.0
type: python-run-function
name: Add Timestamp
id: transforms.add_timestamp
version: '1.0.0'
description: Adds a timestamp column to the input DataFrame.
config:
  type: object
  properties:
    column_name:
      type: string
      title: Column Name
      default: processed_at
      x-ui:
        widget: input
  required:
    - column_name
```

### Step 4: Combine the logic and YAML

Add the `run_function` and `ports` fields to create the complete YAML file. Save it to your workspace, for example `/Workspace/Users/<user-name>/udos/add_timestamp.yaml`:

```yaml
schema: user-defined-operator-v0.1.0
type: python-run-function
name: Add Timestamp
id: transforms.add_timestamp
version: '1.0.0'
description: Adds a timestamp column to the input DataFrame.
config:
  type: object
  properties:
    column_name:
      type: string
      title: Column Name
      default: processed_at
      x-ui:
        widget: input
  required:
    - column_name
ports:
  input:
    - name: in
      title: Input
  output:
    - name: out
      title: Output
run_function:
  type: inline
  code: |
    from typing import Dict, Any

    def run(config: Dict[str, Any], inputs: Dict[str, Any], spark) -> Dict[str, Any]:
        from pyspark.sql import functions as F
        df = inputs["in"]
        result = df.withColumn(config["column_name"], F.current_timestamp())
        return {"out": result}
```

### Step 5: Register the operator

Add the file path to your `.user_defined_operators.yaml` file:

```yaml
operators:
  - /Workspace/Users/<user-name>/udos/add_timestamp.yaml
```

### Step 6: Use the operator in Lakeflow Designer

Open Lakeflow Designer and verify the operator appears in the operator palette. Drag it onto the canvas, connect an input, configure the column name, and run a preview.
