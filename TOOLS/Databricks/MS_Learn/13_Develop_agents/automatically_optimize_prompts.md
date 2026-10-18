---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/automatically_optimize_prompts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/automatically-optimize-prompts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow Prompt Optimization (beta)

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/automatically-optimize-prompts)

<!-- explainer:start -->
> **From Microsoft Learn** - Overview of MLflow's prompt optimization feature using mlflow\.genai.optimize\_prompts().
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/automatically-optimize-prompts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/prompt-version-mgmt/prompt-registry/automatically-optimize-prompts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is currently in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

MLflow offers the [`mlflow.genai.optimize_prompts()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize_prompts) API, which enables you to automatically improve your prompts using evaluation metrics and training data. This feature allows you to enhance prompt effectiveness across any agent framework by applying prompt optimization algorithms, reducing manual effort and ensuring consistent quality.

MLflow supports the [GEPA](https://arxiv.org/abs/2507.19457) optimization algorithm through the [`GepaPromptOptimizer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.optimize.GepaPromptOptimizer) researched and validated by the [Databricks AI Research Team](https://www.databricks.com/blog/building-state-art-enterprise-agents-90x-cheaper-automated-prompt-optimization). GEPA iteratively refines prompts using LLM-driven reflection and automated feedback, leading to systematic and data-driven improvements.

## Key benefits

- **Automatic Improvement**: Optimizes prompts based on evaluation metrics without manual tuning.
- **Data-Driven Optimization**: Uses your training data and custom scorers to guide optimization.
- **Framework Agnostic**: Works with any agent framework, providing broad compatibility.
- **Joint Optimization**: Enable the simultaneous refinement of multiple prompts for best overall performance.
- **Flexible Evaluation**: Provides support for custom scorers and aggregation function.
- **Version Control**: Automatically registers optimized prompts in MLflow Prompt Registry.
- **Extensible**: Plug in custom optimization algorithms by extending the base class.

Important

The `optimize_prompts` API requires **MLflow >= 3.5.0**.

## Prompt optimization example

See [Optimize prompts tutorial](<prompt_optimization_quickstart.md>) for a simple example of prompt optimization.

The API produces an improved prompt that performs better on your evaluation criteria.

### Example: Simple Prompt → Optimized Prompt

**Before Optimization:**

```text
Answer this question: {{question}}
```

**After Optimization:**

```text
Answer this question: {{question}}.
Focus on providing precise,
factual information without additional commentary or explanations.

1. **Identify the Subject**: Clearly determine the specific subject
of the question (e.g., geography, history)
and provide a concise answer.

2. **Clarity and Precision**: Your response should be a single,
clear statement that directly addresses the question.
Do not add extra details, context, or alternatives.

3. **Expected Format**: The expected output should be the exact answer
with minimal words where appropriate.
For instance, when asked about capitals, the answer should
simply state the name of the capital city,
e.g., "Tokyo" for Japan, "Rome" for Italy, and "Paris" for France.

4. **Handling Variations**: If the question contains multiple
parts or variations, focus on the primary query
 and answer it directly. Avoid over-complication.

5. **Niche Knowledge**: Ensure that the responses are based on
commonly accepted geographic and historical facts,
as this type of information is crucial for accuracy in your answers.

Adhere strictly to these guidelines to maintain consistency
and quality in your responses.
```

For a complete explanation, see the [MLflow documentation](https://mlflow.org/docs/latest/genai/prompt-registry/optimize-prompts/)

## Advanced usage

See the following guides for advanced use cases,

- [Optimize prompts using custom scorers](<custom_scorers_00cabb.md>)
- [Optimize multiple prompts together](<multi_prompt_optimization.md>)

## Common use cases

The following sections provide example code for common use cases.

### Improving accuracy

Optimize prompts to produce more accurate outputs:

```python
from mlflow.genai.scorers import Correctness

result = mlflow.genai.optimize_prompts(
    predict_fn=predict_fn,
    train_data=dataset,
    prompt_uris=[prompt.uri],
    optimizer=GepaPromptOptimizer(reflection_model="databricks:/databricks-gpt-5"),
    scorers=[Correctness(model="databricks:/databricks-claude-sonnet-4-5")],
)
```

### Optimize for safeness

Ensure outputs are safe:

```python
from mlflow.genai.scorers import Safety

result = mlflow.genai.optimize_prompts(
    predict_fn=predict_fn,
    train_data=dataset,
    prompt_uris=[prompt.uri],
    optimizer=GepaPromptOptimizer(reflection_model="databricks:/databricks-claude-sonnet-4-5"),
    scorers=[Safety(model="databricks:/databricks-claude-sonnet-4-5")],
)
```

## Troubleshooting

The following sections provide troubleshooting guidance for common errors.

### Issue: Optimization takes too long

**Solution**: Reduce dataset size or reduce the optimizer budget:

```python
# Use fewer examples
small_dataset = dataset[:20]

# Use faster model for optimization
optimizer = GepaPromptOptimizer(
    reflection_model="databricks:/databricks-gpt-5-mini", max_metric_calls=100
)
```

### Issue: No improvement observed

**Solution**: Check your evaluation metrics and increase dataset diversity as follows:

- Ensure scorers accurately measure what you care about.
- Increase training data size and diversity.
- Try to modify optimizer configurations.
- Verify that the form of outputs matches expectations.

### Issue: Prompts not being used

**Solution**: Ensure `predict_fn` calls `mlflow.entities.model_registry.PromptVersion.format`:

```python
# ✅ Correct - loads from registry
def predict_fn(question: str):
    prompt = mlflow.genai.load_prompt(f"prompts:/{prompt_location}@latest")
    return llm_call(prompt.format(question=question))

# ❌ Incorrect - hardcoded prompt
def predict_fn(question: str):
    return llm_call(f"Answer: {question}")
```

## Additional resources

- [Optimize Prompts](https://mlflow.org/docs/latest/genai/prompt-registry/optimize-prompts/) - Learn more about the prompt optimization API.
- [MLflow Tracing](<overview.md>) - Add observability to your agent.
- [Agent Evaluation](<eval_monitor.md>) - Evaluate the quality of your agent.
