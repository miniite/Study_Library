---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/production_monitoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up production monitoring

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up automated quality monitoring in MLflow by scheduling scorers to run on a sample of production GenAI traces for continuous quality assessment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Production monitoring lets you automatically run MLflow 3 scorers on traces from your agents to continuously assess quality. You schedule scorers against an MLflow experiment, and the monitoring service evaluates a configurable sample of incoming traces. Results are attached as feedback to each evaluated trace.

Production monitoring includes the following:

- Automated quality assessment using built-in or custom scorers, including [multi-turn judges](<../evaluate_conversations/_index.md>) for evaluating entire conversations.
- Configurable sampling rates so you can control the tradeoff between coverage and computational cost.
- Use the same scorers in development and production to ensure consistent evaluation.
- Continuous quality assessment with monitoring running in the background.

Note

MLflow 3 production monitoring is compatible with traces logged from MLflow 2.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Configure a SQL warehouse for Unity Catalog traces](<02_Configure_a_SQL_warehouse_for_Unit.md>)
3. [Get started](<03_Get_started.md>)
4. [Best practices](<04_Best_practices.md>)
5. [Troubleshooting](<05_Troubleshooting.md>)
