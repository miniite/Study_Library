---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines/02_How_guidelines_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge - How guidelines work

[← Ways to use guidelines judges](<01_Ways_to_use_guidelines_judges.md>) · [`Guidelines()` judge: global guidelines →](<03_Guidelines_judge_global_guidelines.md>) · section 2/7 of [Create a guidelines LLM judge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Guidelines judges use a specially-tuned LLM to evaluate whether text meets your specified criteria. The judge:

1. **Receives context**: Any JSON dictionary containing the data to evaluate (for example, `request`, `response`, `retrieved_documents`, `user_preferences`). You can reference these keys by name directly in your guidelines. See [Reference context variables](#reference-context-variables)
2. **Applies guidelines**: Your natural language rules defining pass/fail conditions.
3. **Makes judgment**: Returns a binary pass/fail score with detailed rationale.

For more information about the models powering the LLM judges, see [Information about the models powering LLM judges](#llm-judge-trust).

You can change the judge model by using the `model` argument in the judge definition. The model must be specified in the format `<provider>:/<model-name>`, where `<provider>` is a LiteLLM-compatible model provider. If you use `databricks` as the model provider, the model name is the same as the serving endpoint name.

## Prerequisites for running the examples

1. Install MLflow and required packages.

   ```python
   %pip install --upgrade "mlflow[databricks]>=3.4.0"
   dbutils.library.restartPython()
   ```
2. Create an MLflow experiment by following the [setup your environment quickstart](<../agent_observability_and_quality.md>).
