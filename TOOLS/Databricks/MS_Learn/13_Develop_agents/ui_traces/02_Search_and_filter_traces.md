---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ui_traces/02_Search_and_filter_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View traces in the Databricks MLflow UI - Search and filter traces

[← Understand the trace list](<01_Understand_the_trace_list.md>) · [Explore an individual trace →](<03_Explore_an_individual_trace.md>) · section 2/5 of [View traces in the Databricks MLflow UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to view, debug, and observe your application traces within the Databricks MLflow UI and notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The UI offers several ways to find relevant traces:

- **Search bar**: By default, search traces by keyword across their ID, input, and output.
- **Filter with AI**: Click the sparkle icon in the search bar to switch to AI search, then describe the traces you want in plain English (for example, "traces with errors" or "traces slower than 5 seconds") and press Enter. MLflow converts your description into a structured filter over the filterable trace fields. For analytical questions across many traces, open [Genie Code](<../../11_Genie/genie_code_25e92e.md>).
- **Filters dropdown**: Build structured queries on:
  - **Attributes**: `Request` content, `Session time`, `Execution time`, or `Request time`.
  - **Assessments**: Filter by the presence or value of assessments such as `my_scorer` or `professional`.
  - Other fields such as `State`, `Trace name`, `Session`, `User`, and `Tags` (for example, `tags.persona = 'expert'`).
- **Sort dropdown**: Order traces by columns such as `Request time` or `Execution time`.
- **Columns dropdown**: Choose which columns are visible, including specific tags or assessment metrics.



### Metadata filters

In the MLflow UI (Traces tab), you can view the attached metadata:

![trace metadata](<../../_media/trace_metadata_eee7b9_6540f7.png>)

Filter traces in the MLflow UI using these search queries:

```
# Find all traces for a specific user
metadata.`mlflow.trace.user` = 'user-123'

# Find all traces in a session
metadata.`mlflow.trace.session` = 'session-abc-456'

# Find traces for a user within a specific session
metadata.`mlflow.trace.user` = 'user-123' AND metadata.`mlflow.trace.session` = 'session-abc-456'

# Find traces from production environment
metadata.`mlflow.source.type` = 'production'

# Find traces from a specific app version
metadata.app_version = '1.0.0'
```
