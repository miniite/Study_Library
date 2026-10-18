---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/15_Transformations_Python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Python

[← Transformations - Prepare](<14_Transformations_Prepare.md>) · [Organization →](<16_Organization.md>) · section 15/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runs custom Python (PySpark) on the input data.

| Field | Description |
| --- | --- |
| `result` | Assign a single DataFrame to `result`, which becomes the operator's output. |
| `inputs["data"]` | A list of input DataFrames, in upstream order. The operator details pane shows the name of each input, in order. For example, `Available inputs: inputs["data"][0] (customers), inputs["data"][1] (sales)`. |
| Parameters | Call `dbutils.widgets.get()`, such as `dbutils.widgets.get("environment")`, to reference a visual data prep parameter. Designer shows an example above the editor when you open the operator for editing. See [Parameters](<../what_is_lakeflow_designer.md#parameters>). |

A minimal pattern is to use the first input when present, or an empty DataFrame otherwise:

```python
# inputs["data"] is a list of input DataFrames

result = inputs["data"][0] if inputs["data"] else spark.createDataFrame([], "col: string")
```

From there, you can chain DataFrame operations (for example, `select`, `filter`, `withColumn`, or joins) on `result` before the assignment ends, or replace `result` with a new DataFrame built from `inputs["data"]`.

During a preview, the operator's output streams into the output pane as it is produced, including anything you render with `display()` and text you print, so you can see results before the run finishes.

#### Python preview mode

As you build a visual data prep, Designer continuously previews each operator's output on a sample of your data. These previews run your Python code the same way a full run does. That's a problem when your code has side effects, such as calling an external API, sending a notification, or writing to a system outside Unity Catalog. You usually don't want those side effects to fire on every preview.

To let your code tell the two apart, read `config["is_preview"]`, a Boolean value that Designer sets for you:

- `True` during a preview run, so you can skip side effects.
- `False` during a full run, such as when you click **Run** or on a scheduled run.

For example, guard side effects so they run only outside of previews:

```python
result = inputs["data"][0] if inputs["data"] else spark.createDataFrame([], "col: string")

# Side effects run only on a full run or scheduled job, not during previews.
if not config["is_preview"]:
    write_results_to_external_system(result)
```
