---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/core_concepts/01_The_quality_loop_Traces_and_spans"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for agent observability - The quality loop + Traces and spans

[← overview](<_index.md>) · [Assessments: feedback and expectations →](<02_Assessments_feedback_and_expectati.md>) · section 1/4 of [Core concepts for agent observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - The conceptual model behind agent observability and quality, including its components and how they connect in the quality loop. These components include traces, spans, sessions, scorers, evaluation datasets and runs, human feedback, and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/concepts/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## The quality loop

![The agent quality loop: trace, find an issue, collect feedback and curate a dataset, write a scorer, fix the agent, evaluate, and monitor production — which surfaces the next issue.](<../../_media/quality_loop_772ba2_a8fa4a.svg>)

Each section below maps to a stage in this loop.

---

A **trace** is a structured record of one complete execution of your agent — the top-level inputs and outputs, every intermediate step (LLM calls, retriever lookups, tool invocations), latency, and any errors. Traces are the raw material that feeds every other stage in the loop.

Internally, a trace is a tree of **spans**. Each span represents one operation: it records what went in, what came out, how long it took, and any metadata. The root span represents the full agent request; child spans represent sub-operations that occurred during that request.

Traces are stored in Unity Catalog as Delta tables (recommended). That gives you governed access, SQL queryability, and no per-experiment storage cap — the same governance model as any other UC table. Once stored, you can explore traces in the UI, query them with SQL, or ask questions in natural language using Genie Code.

**Related:** [Instrument your agent](<../overview.md>) · [View traces in the UI](<../ui_traces/_index.md>) · [Search and query traces](<../observe_with_traces.md>)

### Sessions

A **session** is a tag that groups related traces from one multi-turn conversation: set `mlflow.trace.session` on each trace. Session grouping lets you evaluate conversation quality end-to-end, not just turn by turn.

---
