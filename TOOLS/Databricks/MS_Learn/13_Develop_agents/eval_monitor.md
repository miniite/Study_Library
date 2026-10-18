---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_monitor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate and improve

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/)

<!-- explainer:start -->
> **From Microsoft Learn** - Evaluate the quality of your agent with MLflow: score traces with LLM judges in a few clicks from the UI, then run the same scorers programmatically on evaluation datasets and build your own judges.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Using a coding agent? Paste this prompt:

```
Read the documentation at https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor and set up evaluation for my agent using scorers and an evaluation dataset.
```

Optionally, install [mlflow/skills](https://github.com/mlflow/skills) for a deeper integration with MLflow.

Evaluation measures whether your agent is actually good — is the response correct, grounded, safe, and complete? MLflow scores your traces with **scorers**: LLM judges and code-based checks that attach a quality assessment to each trace. Start by scoring a few traces from the UI, then move the same scorers into a repeatable `mlflow.genai.evaluate()` loop as your app matures.

## Quick overview: score traces from the UI

Evaluate traces you already have, with no code:

1. In the **Traces** tab, select a few traces using the row checkboxes.
2. Click **Actions** and choose **Evaluate**.

   
3. In the **Run scorer** dialog, pick one or more scorers: choose from the **Pre-built LLM-as-a-judge** scorers (such as Correctness, Completeness, and Fluency), reuse one of your **Registered scorers**, or click **Create scorer**.

   
4. Click **Run scorer**. MLflow runs the scorers on the selected traces, attaches each result to its trace as feedback, and records the run under the **Evaluation runs** tab.

This is the same scoring that powers programmatic evaluation — the judges you pick here are the [built-in LLM judges](<scorers.md>), and the results are recorded as traces with scorer feedback in your experiment.

## Next steps

- [Tutorial: Evaluate and improve an agent](<evaluate_app/_index.md>) — Run `mlflow.genai.evaluate()` on an evaluation dataset to score a whole app version at once and compare versions.
- [Scorers and LLM judges](<scorers.md>) — The built-in judges, what each measures, and when to use them.
- [Set up production monitoring](<production_monitoring/_index.md>) — Run these same scorers automatically on a sample of production traffic.
