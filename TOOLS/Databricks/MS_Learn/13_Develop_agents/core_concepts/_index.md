---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/core_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for agent observability

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - The conceptual model behind agent observability and quality, including its components and how they connect in the quality loop. These components include traces, spans, sessions, scorers, evaluation datasets and runs, human feedback, and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Agent observability and quality](<../agent_observability_and_quality.md>) is built around one repeating loop: **find an issue in your agent, measure it systematically, fix it, confirm the fix, and monitor so it doesn't recur.** Every concept on this page is a piece of that loop.

This page explains each piece and how they relate.

---

## Sections (read in order)

1. [The quality loop + Traces and spans](<01_The_quality_loop_Traces_and_spans.md>)
2. [Assessments: feedback and expectations](<02_Assessments_feedback_and_expectati.md>)
3. [Scorers](<03_Scorers.md>)
4. [Evaluation datasets and runs](<04_Evaluation_datasets_and_runs.md>)
