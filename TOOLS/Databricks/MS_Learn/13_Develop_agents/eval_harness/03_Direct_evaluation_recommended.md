---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_harness/03_Direct_evaluation_recommended"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate your agent - Direct evaluation (recommended)

[← Evaluation modes](<02_Evaluation_modes.md>) · [Answer sheet evaluation →](<04_Answer_sheet_evaluation.md>) · section 3/6 of [Evaluate your agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use mlflow\.genai.evaluate() to test agent quality against datasets and scorers, comparing app versions and catching regressions before release.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow calls your agent directly to generate and evaluate traces. You can either pass your application's entry point wrapped in a Python function (`predict_fn`) or, if your app is deployed as a Databricks Model Serving endpoint, pass that endpoint wrapped in [`to_predict_fn`](<../eval_examples/_index.md>).

By calling your app directly, this mode enables you to reuse the scorers defined for offline evaluation in [production monitoring](<../manage_production_scorers/_index.md>) since the resulting traces will be identical.

As shown in the diagram, data, your app, and selected scorers are provided as inputs to `mlflow.genai.evaluate()`, which runs the app and scorers in parallel and records output as traces and feedback.

![How evaluate works with tracing](<../../_media/eval_with_tracing_129e55_387614.png>)

### Data formats for direct evaluation

For schema details, see [Evaluation dataset reference](<../eval_datasets/_index.md>).

| Field | Data type | Required | Description |
| --- | --- | --- | --- |
| `inputs` | `dict[Any, Any]` | Yes | Dictionary passed to your `predict_fn` |
| `expectations` | `dict[str, Any]` | No | Optional ground truth for scorers |

### Example using direct evaluation

The following code shows an example of how to run the evaluation:

```python
import mlflow
from mlflow.genai.scorers import RelevanceToQuery, Safety

# Your agent with MLflow tracing
@mlflow.trace
def my_chatbot_app(question: str) -> dict:
    # Your app logic here
    if "MLflow" in question:
        response = "MLflow is an open-source platform for managing ML and GenAI workflows."
    else:
        response = "I can help you with MLflow questions."

    return {"response": response}

# Evaluate your app
results = mlflow.genai.evaluate(
    data=[
        {"inputs": {"question": "What is MLflow?"}},
        {"inputs": {"question": "How do I get started?"}}
    ],
    predict_fn=my_chatbot_app,
    scorers=[RelevanceToQuery(), Safety()]
)
```

### Rate limiting model calls

When evaluating models with rate limits (such as third-party APIs or foundation model endpoints), throttle the calls that `mlflow.genai.evaluate()` makes to your app.

In MLflow 3.11.1 and above, a built-in token-bucket limiter throttles `predict_fn` calls across all worker threads. Set `MLFLOW_GENAI_EVAL_PREDICT_RATE_LIMIT` to the maximum number of calls per second:

```bash
# 10 predict_fn calls per minute
export MLFLOW_GENAI_EVAL_PREDICT_RATE_LIMIT=0.167
```

Accepted values are `auto` (the default, an adaptive rate starting at 10 calls per second), a positive number for a fixed rate, or `0` to disable throttling. Related variables:

| Environment variable | Default | Description |
| --- | --- | --- |
| `MLFLOW_GENAI_EVAL_PREDICT_RATE_LIMIT` | `auto` | Maximum `predict_fn` calls per second. |
| `MLFLOW_GENAI_EVAL_SCORER_RATE_LIMIT` | derived | Maximum scorer calls per second. Defaults to the predict rate times the scorer count. |
| `MLFLOW_GENAI_EVAL_MAX_RETRIES` | `3` | Retries for rate-limit (429) errors, applied to both `predict_fn` and scorer calls. |

To enforce a limit without relying on the environment, wrap your predict function instead. This example uses the `ratelimit` library, so install it alongside MLflow:

```bash
pip install ratelimit
```

Pass the wrapper to `predict_fn` so the limiter actually applies:

```python
import mlflow
from mlflow.genai.scorers import RelevanceToQuery, Safety
from ratelimit import limits, sleep_and_retry

# You can replace this with your own predict_fn
predict_fn = mlflow.genai.to_predict_fn("endpoints:/databricks-gpt-oss-20b")

@sleep_and_retry
@limits(calls=10, period=60)  # 10 calls per minute
def rate_limited_predict_fn(**kwargs):
  return predict_fn(**kwargs)

results = mlflow.genai.evaluate(
    data=[{"inputs": {"messages": [{"role": "user", "content": "How does MLflow work?"}]}}],
    predict_fn=rate_limited_predict_fn,
    scorers=[RelevanceToQuery(), Safety()]
)
```

The above rate limit controls calls to your predict\_fn. You can also control the number of workers used to evaluate your agent by [configuring parallelization](#configure-parallelization).
