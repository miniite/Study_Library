---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_dev_workflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-dev-workflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop code-based scorers

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-dev-workflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Iterate quickly on custom code-based scorers for MLflow GenAI evaluation by generating traces once, then reusing them as you refine each scorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-dev-workflow](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-dev-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In MLflow Evaluation for AI, [custom code-based scorers](<custom_scorers.md>) allow you to define flexible evaluation metrics for your agent or application.

As you develop scorers, you will often need to iterate quickly. Use this developer workflow to update your scorer without rerunning your entire app each time:

1. Define evaluation data
2. Generate traces from your app
3. Query and store the resulting traces
4. As you iterate on your scorer, evaluate using the stored traces

The [example notebook](#example-notebook) contains all code from this tutorial.

## Prerequisites: Set up MLflow, and define your application

Update `mlflow[databricks]` to the latest version for the best GenAI experience, and install `openai` since the example app below uses the OpenAI client.

```python
%pip install -q --upgrade "mlflow[databricks]>=3.14.0" "openai>=1.0.0"
dbutils.library.restartPython()
```

The examples on this page access traces stored in Unity Catalog. Configure a SQL warehouse before you run them:

```python
import os

os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
```

The `mlflow.openai.autolog()` call below automatically instruments the application with MLflow Tracing. The recorded traces will be the inputs to scorers during evaluation.

```python
import mlflow
from mlflow.entities.trace_location import UnityCatalog

mlflow.openai.autolog()

# Set up MLflow tracking to Databricks.
mlflow.set_tracking_uri("databricks")
mlflow.set_experiment(
    experiment_name="/Shared/docs-demo",
    trace_location=UnityCatalog(
        catalog_name="<UC_CATALOG_NAME>",
        schema_name="<UC_SCHEMA_NAME>",
        table_prefix="<UC_TABLE_PREFIX>",
    ),
)
```

Use the `databricks-openai` package to get an OpenAI client that connects to Databricks-hosted LLMs. Select a model from the [available foundation models](<../12_Unity_Gateway/supported_models/_index.md>):

```python
from databricks_openai import DatabricksOpenAI

# Create an OpenAI client that is connected to Databricks-hosted LLMs
client = DatabricksOpenAI()

# Select an LLM
model_name = "databricks-claude-sonnet-4-6"
```

Create a simple question-answering assistant app for this tutorial:

```python
@mlflow.trace
def sample_app(messages: list[dict[str, str]]):
    # 1. Prepare messages for the LLM
    messages_for_llm = [
        {"role": "system", "content": "You are a helpful assistant."},
        *messages,
    ]

    # 2. Call LLM to generate a response
    response = client.chat.completions.create(
        model= model_name,
        messages=messages_for_llm,
    )
    return response.choices[0].message.content

sample_app([{"role": "user", "content": "What is the capital of France?"}])
```

## Step 1: Define evaluation data

The evaluation data below is a list of requests for the LLM to answer. For this app, the requests can be simple questions or conversations with multiple messages.

```python
eval_dataset = [
    {
        "inputs": {
            "messages": [
                {"role": "user", "content": "How much does a microwave cost?"},
            ]
        },
    },
    {
        "inputs": {
            "messages": [
                {
                    "role": "user",
                    "content": "Can I return the microwave I bought 2 months ago?",
                },
            ]
        },
    },
    {
        "inputs": {
            "messages": [
                {
                    "role": "user",
                    "content": "I'm having trouble with my account.  I can't log in.",
                },
                {
                    "role": "assistant",
                    "content": "I'm sorry to hear that you're having trouble with your account.  Are you using our website or mobile app?",
                },
                {"role": "user", "content": "Website"},
            ]
        },
    },
]
```

## Step 2: Generate traces from your app

Use [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) to generate traces from the app. Since `evaluate()` requires at least one scorer, define a placeholder scorer for this initial trace generation:

```python
from mlflow.genai.scorers import scorer

@scorer
def placeholder_metric() -> int:
    # placeholder return value
    return 1
```

Run evaluation using the placeholder scorer:

```python
eval_results = mlflow.genai.evaluate(
    data=eval_dataset,
    predict_fn=sample_app,
    scorers=[placeholder_metric]
)
```

After running the above code, you should have one trace in your experiment for each row in your evaluation dataset. Databricks Notebooks also display trace visualizations as part of cell results. The LLM's response generated by the `sample_app` during evaluation appears in the notebook Trace UI's **Outputs** field and in the MLflow Experiment UI's **Response** column.

![Generated Sample Traces](<../_media/generated_sample_traces_0dbe81_cc034b.png>)

## Step 3: Query and store the resulting traces

Store the generated traces in a local variable. The [`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=search_traces#mlflow.search_traces) function returns a Pandas DataFrame of traces.

```python
generated_traces = mlflow.search_traces(run_id=eval_results.run_id)
generated_traces
```

## Step 4: As you iterate on your scorer, call `evaluate()` using the stored traces

Pass the Pandas DataFrame of traces directly to `evaluate()` as an input dataset. This allows you to quickly iterate on your metric without having to re-run your app. The code below runs a new scorer on the precomputed `generated_traces`.

```python
from mlflow.genai.scorers import scorer

@scorer
def response_length(outputs: str) -> int:
    # Example metric.
    # Implement your actual metric logic here.
    return len(outputs)

# Note the lack of a predict_fn parameter.
mlflow.genai.evaluate(
    data=generated_traces,
    scorers=[response_length],
)
```

## Example notebook

The following notebook includes all of the code on this page.

#### Developer workflow for code-based scorers for MLflow Evaluation

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow3/custom-scorer-dev-workflow.html)

## Additional resources

- [Custom LLM scorers](<custom_judge.md>) - Learn about semantic evaluation using LLM-as-a-judge metrics, which can be simpler to define than code-based scorers.
- [Run scorers in production](<production_monitoring/_index.md>) - Deploy your scorers for continuous monitoring.
- [Build evaluation datasets](<build_eval_dataset/_index.md>) - Create test data for your scorers.
- [Code-based scorer reference](<custom_scorer_reference/_index.md>) - Reference for `@scorer` and `Scorer`, including signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
