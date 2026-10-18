---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/evaluate_prompts/06_Step_6_Compare_results_and_select"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate and compare prompt versions - Step 6: Compare results and select best version

[← Step 5: Run comparative evaluation](<05_Step_5_Run_comparative_evaluation.md>) · [overview ↑](<_index.md>) · section 6/6 of [Evaluate and compare prompt versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to evaluate different prompt versions to identify the most effective ones for your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/evaluate-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Analyze the results to identify the best performing prompt:

```python
# Compare versions across all metrics
print("=== Version Comparison ===")
for version, result in results.items():
    correctness_score = get_metric(result, CORRECTNESS_METRIC)
    compliance_score = get_metric(result, COMPLIANCE_METRIC)
    print(f"{version}:")
    print(f"  Correctness: {correctness_score:.2f}")
    print(f"  Sentence compliance: {compliance_score:.2f}")
    print()

# Calculate composite scores
print("=== Composite Scores ===")
composite_scores = {}
for version, result in results.items():
    correctness = get_metric(result, CORRECTNESS_METRIC)
    compliance = get_metric(result, COMPLIANCE_METRIC)
    # Weight correctness more heavily (70%) than compliance (30%)
    composite = 0.7 * correctness + 0.3 * compliance
    composite_scores[version] = composite
    print(f"{version}: {composite:.2f}")

# Find best version
best_version = max(composite_scores.items(), key=lambda x: x[1])
print(f"\nBest performing version: {best_version[0]} (score: {best_version[1]:.2f})")

# Show why this version is best
best_results = results[best_version[0]]
print(f"\nWhy {best_version[0]} is best:")
print(f"- Captures {get_metric(best_results, CORRECTNESS_METRIC):.0%} of expected facts")
print(f"- Follows sentence requirements {get_metric(best_results, COMPLIANCE_METRIC):.0%} of the time")
```

After identifying the best performing prompt version through evaluation, you're ready to deploy it. To learn how to use aliases for production deployment, see [Use prompts in deployed apps](<../use_prompts_in_deployed_apps.md>).

## Example notebook

For a complete working example, see the following notebook.

#### Evaluating an agent quickstart notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow3/evaluate-prompts.html)

## Additional resources

- [Evaluation Harness](<../eval_harness/_index.md>) - Deep dive into `mlflow.genai.evaluate()`
- [Predefined scorers](<../scorers.md>) - Available scorers for prompt evaluation
- [Custom prompt judges](<../custom_judge.md>) - Create sophisticated evaluation metrics
- [Track prompts with app versions](<../track_prompts_app_versions/_index.md>) - Link evaluated prompt versions to your application versions
- [Use prompts in deployed apps](<../use_prompts_in_deployed_apps.md>) - Deploy your best-performing prompts with aliases
