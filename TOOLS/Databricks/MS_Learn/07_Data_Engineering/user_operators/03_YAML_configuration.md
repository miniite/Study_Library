---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/03_YAML_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - YAML configuration

[← Operator logic](<02_Operator_logic.md>) · [Register and deploy your operator to Lakeflow Designer →](<04_Register_and_deploy_your_operator.md>) · section 3/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The YAML configuration tells Lakeflow Designer how to present the operator in the UI. It defines the operator's name, description, input parameters, UI widgets, and ports. Each configuration field is a property with a type, title, and optional `x-ui` widget hints:

```yaml
config:
  type: object
  properties:
    my_param:
      type: string
      title: My Parameter
      x-ui:
        widget: input
    my_expression:
      type: string
      title: Column
      format: expression
      x-ui:
        widget: expression
        port: in
    my_number:
      type: number
      title: Count
      default: 10
      minimum: 0
      maximum: 100
  required:
    - my_param
    - my_expression
```

For full details on the YAML schema, including all widget types and configuration options, see [User-defined operator YAML reference](<../operators_yaml_ref/_index.md>).

### Ports

Ports define the inputs and outputs for your operator:

```yaml
ports:
  input:
    - name: in
      title: Input Data
      mime: application/vnd.databricks.dataframe
      required: true
      allowMultiple: false
  output:
    - name: out
      title: Output Data
```

### YAML for Python run function operators

For `python-run-function` operators, the YAML file is standalone and includes a `run_function` field with inline Python code:

```yaml
schema: user-defined-operator-v0.1.0
type: python-run-function
name: Filter Rows
id: filter_rows
version: '1.0.0'
description: Filters rows based on a SQL expression.
config:
  type: object
  properties:
    filter_expression:
      type: string
      title: Filter Expression
      x-ui:
        widget: input
  required:
    - filter_expression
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
    def run(config, inputs, spark):
        df = inputs["in"]
        filtered = df.filter(config["filter_expression"])
        return {"out": filtered}
```

### YAML for Unity Catalog functions

For UC-based operators, embed the YAML configuration as a comment or docstring in your function.

**In SQL** (use `/* ... */` comment):

```sql
RETURN(/*
  schema: user-defined-operator-v0.1.0
  type: uc-udf
  name: Calculate BMI
  id: calculate_bmi
  version: "1.0.0"
  description: Calculates BMI from weight and height.
  config:
    type: object
    properties:
      weight_kg:
        type: string
        title: Weight (in kg)
        format: expression
        x-ui:
          widget: expression
          port: in
      height_m:
        type: string
        title: Height (in meters)
        format: expression
        x-ui:
          widget: expression
          port: in
    required:
      - weight_kg
      - height_m
  ports:
    input:
      - name: in
        title: Input Data
    output:
      - name: out
        title: Output
    */
  SELECT weight_kg / (height_m * height_m)
);
```

**In Python** (use `""" ... """` docstring):

```sql
AS $$
  """
  schema: user-defined-operator-v0.1.0
  type: uc-udf
  name: Calculate BMI
  id: calculate_bmi
  version: "1.0.0"
  description: Calculates BMI from weight and height.
  config:
    type: object
    properties:
      weight_kg:
        type: string
        title: Weight (in kg)
        format: expression
        x-ui:
          widget: expression
          port: in
      height_m:
        type: string
        title: Height (in meters)
        format: expression
        x-ui:
          widget: expression
          port: in
    required:
      - weight_kg
      - height_m
  ports:
    input:
      - name: in
        title: Input Data
    output:
      - name: out
        title: Output
  """

  return weight_kg / (height_m ** 2)
$$;
```
