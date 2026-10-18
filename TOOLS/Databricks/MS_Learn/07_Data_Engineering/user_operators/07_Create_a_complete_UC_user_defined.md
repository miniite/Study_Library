---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/07_Create_a_complete_UC_user_defined"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Create a complete UC user-defined operator

[← Create a complete python-run-function user-defined operator](<06_Create_a_complete_python_run_funct.md>) · [Troubleshooting →](<08_Troubleshooting.md>) · section 7/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following steps walk through creating a UC-based `uc-udf` operator.

### Step 1: Define the logic

Write and test your function logic in a notebook:

```python
def double_value(input_value: float) -> float:
    if input_value is None:
        return None
    return input_value * 2
```

### Step 2: Create the YAML configuration

Define the operator metadata, configuration fields, and ports:

```yaml
schema: user-defined-operator-v0.1.0
type: uc-udf
name: Double Value
id: math.double_value
version: '1.0.0'
description: Doubles the input value
config:
  type: object
  properties:
    input_value:
      type: string
      title: Input Value
      format: expression
      x-ui:
        widget: expression
        port: input_data
  required:
    - input_value
ports:
  input:
    - name: input_data
      title: Input
  output:
    - name: out
      title: Output
```

### Step 3: Combine the logic and YAML

Create the Unity Catalog function with the YAML embedded as a docstring. The example creates the function in `main.example_output`. Create the schema first if it doesn't exist:

```sql
CREATE SCHEMA IF NOT EXISTS main.example_output
```

```sql
CREATE OR REPLACE FUNCTION main.example_output.double_value(input_value DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
AS $$
  """
  schema: user-defined-operator-v0.1.0
  type: uc-udf
  name: Double Value
  id: math.double_value
  version: "1.0.0"
  description: Doubles the input value
  config:
    type: object
    properties:
      input_value:
        type: string
        title: Input Value
        format: expression
        x-ui:
          widget: expression
          port: input_data
    required:
      - input_value
  ports:
    input:
      - name: input_data
        title: Input
    output:
      - name: out
        title: Output
  """

  def double_value(input_value: float) -> float:
      if input_value is None:
          return None
      return input_value * 2

  return double_value(input_value)
$$
```

### Step 4: Test the function

Test the function. It returns `10`.

```sql
SELECT main.example_output.double_value(5) AS result;
```

### Step 5: Register the operator

Add the Unity Catalog function reference to your `.user_defined_operators.yaml` file:

```yaml
operators:
  - catalog: main
    schema: example_output
    functionName: double_value
```

### Step 6: Use the operator in Lakeflow Designer

Open Lakeflow Designer and verify the operator appears in the operator palette. Drag it onto the canvas, connect an input, and run a preview.
