---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ui_traces/04_Common_debugging_scenarios"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View traces in the Databricks MLflow UI - Common debugging scenarios

[← Explore an individual trace](<03_Explore_an_individual_trace.md>) · [Tracing in Databricks notebooks →](<05_Tracing_in_Databricks_notebooks.md>) · section 4/5 of [View traces in the Databricks MLflow UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to view, debug, and observe your application traces within the Databricks MLflow UI and notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the MLflow Tracing UI to address common debugging and observability needs:

1. **Identify slow traces (latency bottlenecks)**:

   - **Trace list**: Sort by "Execution time" in descending order to bring the slowest traces to the top.
   - **Detailed view**: Open a slow trace and examine the "Trace breakdown" panel. The waterfall display highlights the longest-running operations, which pinpoints bottlenecks in your application's flow.

   
2. **Find traces from a particular user**:

   - **Filters**: If you have [tracked user information](<../enrich_traces/_index.md>) and it is available as a filter (under "Attributes" or a "User" filter), select or enter the user ID.
   - **Search and tags**: If user IDs are stored as tags such as `mlflow.trace.user`, search with `tags.mlflow.trace.user = 'user_example_123'`.

   
3. **Locate traces with failures (errors)**:

   - **Filters**: Select the `State` attribute and choose `ERROR` to see only traces that failed.
   - **Detailed view**: Select the errored span in the "Trace breakdown", then open its "Events" tab to view the exception message and stack trace.

   ![Locating Error Traces UI](<../../_media/locating_error_traces_ui_ff46c8_974c2d.png>)
4. **Identify traces with negative feedback or issues**:

   - **Assessment filters**: If you [collect user feedback or run evaluations](<../enrich_traces/_index.md>) that produce assessments (such as a boolean `is_correct` or a numeric `relevance_score`), filter by assessment name and value (for example, `is_correct = false` or `relevance_score < 0.5`).
   - **View assessments**: Open a trace and check the "Assessments" panel or individual span assessments to see logged feedback, scores, and rationales.

   ![Identifying negative feedback UI](<../../_media/identifying_negative_feedback_ui_ea093e_40e75e.png>)
