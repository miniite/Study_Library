---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/core_concepts/02_Assessments_feedback_and_expectati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for agent observability - Assessments: feedback and expectations

[← The quality loop + Traces and spans](<01_The_quality_loop_Traces_and_spans.md>) · [Scorers →](<03_Scorers.md>) · section 2/4 of [Core concepts for agent observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - The conceptual model behind agent observability and quality, including its components and how they connect in the quality loop. These components include traces, spans, sessions, scorers, evaluation datasets and runs, human feedback, and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An **assessment** is a quality measurement attached to a trace. There are two kinds:

| Type | Who adds it | What it captures |
| --- | --- | --- |
| **Feedback** | Scorers, end users, domain experts | A quality judgment: pass/fail, numeric score, or free-text comment. Examples: a [`Safety`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Safety) scorer marking a response as unsafe; a thumbs-down from an end user. |
| **Expectations** | Domain experts | The correct output for a given input — ground truth. Examples: the expected answer to a question; the required facts a response must contain. |

Feedback is the primary signal in routine quality work; you don't need expectations to get value from MLflow. Expectations are optional but enable the most precise scoring: judges like [`Correctness`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Correctness) compare the agent's response against a known-good answer.

**Related:** [Dev annotations](<../dev_annotations/_index.md>) · [Expert feedback](<../live_app_testing.md>) · [Collect user feedback](<../enrich_traces/_index.md>)

---
