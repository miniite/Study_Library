---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/user_operators/02_Operator_logic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operators in Lakeflow Designer - Operator logic

[← Create a local user-defined operator with Genie Code](<01_Create_a_local_user_defined_operat.md>) · [YAML configuration →](<03_YAML_configuration.md>) · section 2/9 of [User-defined operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Add user-defined operators to the Lakeflow Designer canvas alongside built-in ones. Build them as python-run-functions or as Unity Catalog UDFs and UDTFs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/user-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Python run function user-defined operator logic

Every `python-run-function` operator must define a `run()` function:

```python
def run(config: Dict[str, Any], inputs: Dict[str, Any], spark) -> Dict[str, Any]:
```

- **`config`**: User-configured values from the UI, keyed by property name.
- **`inputs`**: Input DataFrames, keyed by input port `name`.
- **`spark`**: The active SparkSession.
- **Returns**: A dictionary mapping output port `name` values to DataFrames.

The following example filters rows from an input DataFrame:

```python
def run(config, inputs, spark):
    df = inputs["in"]
    filtered = df.filter(config["filter_expression"])
    return {"out": filtered}
```

If your operator requires external pip packages, add the `environment` field to the YAML:

```yaml
environment:
  environment_version: '4'
  dependencies:
    - requests==2.31.0
    - beautifulsoup4==4.12.0
```

### UDF and UDTF operator logic

You can write UC functions in SQL or Python. Python functions are wrapped in a SQL `CREATE FUNCTION` statement:

**SQL function:**

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.calculate_bmi(weight_kg DOUBLE, height_m DOUBLE)
RETURNS DOUBLE
LANGUAGE SQL
RETURN
  SELECT weight_kg / (height_m * height_m);
```

**Python function (wrapped in SQL):**

```sql
CREATE OR REPLACE FUNCTION my_catalog.my_schema.calculate_bmi(weight_kg DOUBLE, height_m DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
AS $$
  return weight_kg / (height_m ** 2)
$$;
```

UDFs process a single value at a time and return a calculated value. UDTFs process tables row by row and can maintain state across all rows. Use `uc-udf` for column-level transforms and `uc-udtf` for operations like ML clustering or aggregation.

Additionally, UDTFs require you to define three key methods: `__init__()`, `eval()`, and `terminate()`:

```python
class MyOperator:
    def __init__(self):
        # Called before processing - initialize any values needed.
        ...

    def eval(self, row, id_column, columns, k):
        # Called one time per input row - accumulate data here.
        ...

    def terminate(self):
        # Called after all rows - perform final calculations and yield results.
        ...
```

Note

UDTF return tables must have fixed, explicit types. You can't reference input column types in the return configuration.
