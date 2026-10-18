---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_api_reference/04_Import_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AutoML Python API reference - Import notebook

[← Forecast](<03_Forecast.md>) · [`AutoMLSummary` →](<05_AutoMLSummary.md>) · section 4/6 of [AutoML Python API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to create AutoML runs using the AutoML API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl/automl-api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `databricks.automl.import_notebook` method imports a notebook that has been saved as an MLflow artifact. This method returns an [ImportNotebookResult](#importnotebookresult).

```python
databricks.automl.import_notebook(
  artifact_uri: str,
  path: str,
  overwrite: bool = False
) -> ImportNotebookResult:
```

| Parameters | Type | Description |
| --- | --- | --- |
| `artifact_uri` | `str` | The URI of the MLflow artifact that contains the trial notebook. |
| `path` | `str` | The path in the Databricks workspace where the notebook should be imported. This must be an absolute path. The directory will be created if it does not exist. |
| `overwrite` | `bool` | Whether to overwrite the notebook if it already exists. It is `False` by default. |

### Import notebook example

```python
summary = databricks.automl.classify(...)
result = databricks.automl.import_notebook(summary.trials[5].artifact_uri, "/Users/you@yourcompany.com/path/to/directory")
print(result.path)
print(result.url)
```
