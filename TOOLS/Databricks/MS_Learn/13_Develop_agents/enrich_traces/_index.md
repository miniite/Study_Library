---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/enrich_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enrich traces: tags, context, and feedback

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces)

<!-- explainer:start -->
> **From Microsoft Learn** - Attach tags, metadata, and context to MLflow traces, and collect end-user feedback as assessments — enriching traces for search, debugging, and quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you instrument your agent to emit traces, you can enrich those traces with additional
information that makes them useful for search, debugging, and quality monitoring:

- **Tags and metadata** — key-value pairs for organizing, filtering, and annotating traces.
- **Context** — user ID, session ID, environment, and agent version for cohort analysis and
  deployment-specific debugging.
- **End-user feedback** — ratings and comments captured as assessments on traces, giving you a
  ground-truth quality signal from production.

A key production pattern is end-user feedback. When someone clicks thumbs up or down, or leaves a
comment in your deployed app, log it as an assessment on the trace for that interaction. Keeping the
feedback attached to the originating execution makes it immediately useful downstream — for debugging
the specific request and for building evaluation datasets from real successes and failures.

## Sections (read in order)

1. [Requirements + Tags and metadata](<01_Requirements_Tags_and_metadata.md>)
2. [Add context to traces](<02_Add_context_to_traces.md>)
3. [Collect user feedback](<03_Collect_user_feedback.md>)
4. [Additional resources](<04_Additional_resources.md>)
