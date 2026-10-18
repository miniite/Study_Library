---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorers

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorers)

<!-- explainer:start -->
> **From Microsoft Learn** - Create custom code-based scorers in MLflow with Python to implement bespoke evaluation logic, wrap built-in LLM judges, and assess specific quality dimensions of your agent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorers](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Code-based [scorers](<scorers.md>) are Python functions that you create. Use them when [built-in LLM judges](<judges.md>) and [custom LLM judges](<custom_judge.md>) don't fit your evaluation needs. For example, code-based scorers enable you to:

- Define a custom heuristic or programmatic evaluation metric.
- Customize how trace data is mapped to a [Databricks built-in LLM judge](<judges.md>).
- Use your own LLM (instead of a Databricks-hosted LLM judge) for evaluation.
- Other use cases where you need more flexibility and control than provided by [custom LLM judges](<custom_judge.md>).

You can use the same code-based scorer for [evaluation in development](<evaluate_app/_index.md>) and [monitoring in production](<production_monitoring/_index.md>).

## Choose a definition style

MLflow supports two ways to define a code-based scorer:

| Approach | Use when | Production monitoring |
| --- | --- | --- |
| [`@scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.scorer) decorator | Most cases. Recommended starting point. | Supported (when defined and registered from a Databricks notebook). |
| [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer) class | You need stateful scorers, complex initialization, or Pydantic fields. | Not supported. |

Note

Production monitoring supports [built-in LLM judges](<judges.md>) and `@scorer`-decorated functions. Class-based `Scorer` subclasses are **not supported** for production monitoring. If you need stateful scorers in production, use the `@scorer` decorator and manage state inside the function body.

`@scorer`-decorated functions used in production monitoring must be defined and registered from a **Databricks notebook**. The monitoring service serializes the function code for remote execution, and this serialization requires the notebook environment. For details, see [Custom scorer design](<production_monitoring/04_Best_practices.md#custom-scorer-design>).

## Additional resources

- [Develop code-based scorers](<custom_scorer_dev_workflow.md>) - Step through the development workflow for code-based scorers.
- [Code-based scorer examples](<code_based_scorer_examples/_index.md>) - Worked examples covering common code-based scorer patterns.
- [Evaluate your agent](<eval_harness/_index.md>) - Understand how [`mlflow.genai.evaluate()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.evaluate) uses your scorers.
- [Set up production monitoring](<production_monitoring/_index.md>) - Deploy scorers for continuous monitoring.
- [Code-based scorer reference](<custom_scorer_reference/_index.md>) - Reference for `@scorer` and `Scorer`, including signatures, inputs, outputs, metric naming, error handling, and accessing secrets.

**Next step:** [Develop code-based scorers](<custom_scorer_dev_workflow.md>)
