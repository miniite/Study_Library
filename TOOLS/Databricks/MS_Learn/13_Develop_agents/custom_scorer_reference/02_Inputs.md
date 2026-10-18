---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_reference/02_Inputs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer reference - Inputs

[← `@scorer` decorator](<01_scorer_decorator.md>) · [Outputs →](<03_Outputs.md>) · section 2/7 of [Code-based scorer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Reference for custom code-based scorers in MLflow GenAI evaluation: function and class signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scorers receive the complete [MLflow trace](<../overview.md>) containing all spans, attributes, and outputs. MLflow also extracts commonly needed data and passes it as named arguments. All input arguments are optional, so declare only what your scorer needs:

- `inputs`: The request sent to your app (for example, user query, context).
- `outputs`: The response from your app (for example, generated text, tool calls).
- `expectations`: Ground truth or labels (for example, expected response, guidelines).
- `trace`: The complete MLflow trace including all spans, allowing analysis of intermediate steps, latency, tool usage, and more. The trace is passed to the custom scorer as an instantiated [`mlflow.entities.trace` class](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace).

When running [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate), the `inputs`, `outputs`, and `expectations` parameters can be specified in the `data` argument, or parsed from the trace.

[Registered scorers for production monitoring](<../manage_production_scorers/_index.md>) always parse the `inputs` and `outputs` parameters from the trace. `expectations` is not available.
