---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/operators_yaml_ref/07_run_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined operator YAML reference - `run_function`

[← Options sources](<06_Options_sources.md>) · [`environment` →](<08_environment.md>) · section 7/10 of [User-defined operator YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Reference for the user-defined-operator-v0.1.0 YAML schema in Lakeflow Designer: root properties, ports, config fields, UI widgets, options, and run functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref](https://learn.microsoft.com/en-us/azure/databricks/designer/operators-yaml-ref); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `run_function` property lets you embed Python code directly in the YAML configuration for `python-run-function` operators. This eliminates the need to register a separate Unity Catalog function.

```yaml
run_function:
  type: inline
  code: |
    def run(config, inputs, spark):
        df = inputs["data"]
        threshold = config["threshold"]
        return {"out": df.filter(df["score"] > threshold)}
```

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | **Yes** | Must be `inline`. |
| `code` | string | **Yes** | Python source code. Must define a `run()` function. |

The `run()` function receives three arguments:

- **`config`**: A dictionary of configuration values set by the user in the UI.
- **`inputs`**: A dictionary mapping input port names to DataFrames.
- **`spark`**: The active SparkSession.

The function must return a dictionary mapping output port names to DataFrames. The keys must exactly match the `name` field of each output port defined in `ports.output`. For example, with an output port named `out`:

```python
return {"out": result_df}
```

With multiple output ports:

```python
return {"match": match_df, "rest": rest_df}
```
