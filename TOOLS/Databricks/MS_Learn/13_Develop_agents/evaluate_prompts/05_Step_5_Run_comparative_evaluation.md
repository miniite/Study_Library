---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_prompts/05_Step_5_Run_comparative_evaluation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate and compare prompt versions - Step 5: Run comparative evaluation

[← Step 4: Create evaluation functions and custom metrics](<04_Step_4_Create_evaluation_functions.md>) · [Step 6: Compare results and select best version →](<06_Step_6_Compare_results_and_select.md>) · section 5/6 of [Evaluate and compare prompt versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to evaluate different prompt versions to identify the most effective ones for your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Evaluate each prompt version using both built-in and custom scorers:

```python
from mlflow.genai.scorers import Correctness

# Define scorers
scorers = [
    Correctness(),  # Checks expected facts
    sentence_count_judge,  # Custom sentence count judge
]

CORRECTNESS_METRIC = "correctness/mean"
COMPLIANCE_METRIC = "sentence_count_compliance/mean"

def get_metric(eval_results, metric_name: str) -> float:
    if metric_name not in eval_results.metrics:
        raise KeyError(
            f"Metric '{metric_name}' is missing. Available metrics: {sorted(eval_results.metrics)}."
        )
    return eval_results.metrics[metric_name]

# Evaluate each version
results = {}

for version in [1, 2]:
    print(f"\nEvaluating version {version}...")

    with mlflow.start_run(run_name=f"summary_v{version}_eval"):
        mlflow.log_param("prompt_version", version)

        # Run evaluation
        eval_results = mlflow.genai.evaluate(
            predict_fn=create_summary_function(PROMPT_NAME, version),
            data=eval_dataset,
            scorers=scorers,
        )

        results[f"v{version}"] = eval_results
        print(f"  Correctness score: {get_metric(eval_results, CORRECTNESS_METRIC):.2f}")
        print(f"  Sentence compliance: {get_metric(eval_results, COMPLIANCE_METRIC):.2f}")
```
