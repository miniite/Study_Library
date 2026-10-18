---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_harness/01_When_to_use_Quick_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate your agent - When to use + Quick reference

[← overview](<_index.md>) · [Evaluation modes →](<02_Evaluation_modes.md>) · section 1/6 of [Evaluate your agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use mlflow\.genai.evaluate() to test agent quality against datasets and scorers, comparing app versions and catching regressions before release.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use

- Nightly or weekly checks of your app against curated evaluation datasets
- Validating prompt or model changes across app versions
- Before a release or PR to prevent quality regressions

The `mlflow.genai.evaluate()` function runs your agent against an evaluation dataset using specified scorers and optionally a prediction function or model ID, returning an `EvaluationResult`.

```python
def mlflow.genai.evaluate(
    data: Union[pd.DataFrame, List[Dict], mlflow.genai.datasets.EvaluationDataset],  # Test data.
    scorers: list[mlflow.genai.scorers.Scorer],  # Quality metrics, built-in or custom.
    predict_fn: Optional[Callable[..., Any]] = None,  # App wrapper. Used for direct evaluation only.
    model_id: Optional[str] = None,  # Optional version tracking.
) -> mlflow.models.evaluation.base.EvaluationResult:
```

- For API details, see  [Parameters for `mlflow.genai.evaluate()`](#parameters) or the [MLflow documentation](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate).
- For details on `EvaluationDataset`, see [Building MLflow evaluation datasets](<../build_eval_dataset/_index.md>).

## Requirements

1. Install MLflow and required packages.

   ```bash
   pip install --upgrade "mlflow[databricks]>=3.1.0" openai "databricks-connect>=16.1"
   ```
2. Create an MLflow experiment by following the [setup your environment quickstart](<../agent_observability_and_quality.md>).

### (Optional) Configure parallelization

MLflow by default uses background threadpool to speed up the evaluation process. To configure the number of workers, set the environment variable `MLFLOW_GENAI_EVAL_MAX_WORKERS`.

```bash
export MLFLOW_GENAI_EVAL_MAX_WORKERS=10
```
