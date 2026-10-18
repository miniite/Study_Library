---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ui_traces/01_Understand_the_trace_list"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View traces in the Databricks MLflow UI - Understand the trace list

[← overview](<_index.md>) · [Search and filter traces →](<02_Search_and_filter_traces.md>) · section 1/5 of [View traces in the Databricks MLflow UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to view, debug, and observe your application traces within the Databricks MLflow UI and notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The trace list gives a high-level overview of your traces, with sortable columns:

- **Trace ID**: The unique identifier for each trace.
- **Request**: A preview of the input that triggered the trace.
- **Response**: A preview of the trace's final output.
- **Session**: The session identifier that groups related traces, such as the turns in a conversation. Shown when provided.
- **User**: The user identifier. Shown when provided.
- **Execution time**: The total time the trace took to complete.
- **Request time**: The timestamp when the trace started.
- **Run name**: The name of the associated MLflow Run, linked to it, when the trace belongs to a Run.
- **Source**: The origin of the trace, such as the instrumented library or component (`openai`, `langchain`, or a custom trace name).
- **State**: The trace status (`OK`, `ERROR`, `IN_PROGRESS`).
- **Trace name**: The name assigned to the trace, usually the root span's name.
- **Assessments**: One column per assessment type (for example, `my_scorer`, `professional`). A summary section above the list shows aggregated assessment metrics, such as averages or pass/fail rates, across the visible traces.
- **Tags**: Tags shown as columns (for example, `persona`, `style`).
