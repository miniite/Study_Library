---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ui_traces/03_Explore_an_individual_trace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View traces in the Databricks MLflow UI - Explore an individual trace

[← Search and filter traces](<02_Search_and_filter_traces.md>) · [Common debugging scenarios →](<04_Common_debugging_scenarios.md>) · section 3/5 of [View traces in the Databricks MLflow UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to view, debug, and observe your application traces within the Databricks MLflow UI and notebooks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/ui-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To inspect a specific trace, click its **Request** or **Trace Name** in the list. The detailed trace view has two tabs:

- **Summary**: A high-level overview of the trace. It shows the root span's inputs and outputs, key intermediate spans, and any exceptions raised during the trace. Use the **Default**, **JSON**, and **Table** toggles to change how inputs and outputs render.
- **Details & Timeline**: The full span breakdown with per-span details, described in the following section.

![Trace Detail Overview](<../../_media/trace_detail_overview_new_1cbffa_260c2d.png>)

The **Details & Timeline** tab has three panels:

1. **Trace breakdown (left panel)**:

   - Displays the span hierarchy as a tree or waterfall chart. It shows all spans in the trace, their parent-child relationships, and their execution order and duration.
   - Select a span to inspect its details.
2. **Span details (center panel)**:

   - When you select a span, this panel shows its details, organized into tabs:
     - **Chat**: For chat-based LLM interactions, a rendered view of the conversation flow (user, assistant, and tool messages).

       ![Span Detail Chat Tab](<../../_media/span_detail_chat_tab_new_4fb8f2_99ee4d.png>)
     - **Inputs / Outputs**: The raw input passed to the operation and the raw output it returned. For large content, use the "See more" / "See less" toggle to expand or collapse the view.

       ![Span Detail IO Tab](<../../_media/span_detail_io_tab_new_d8c892_9a67d4.png>)
     - **Attributes**: Key-value metadata specific to the span (for example, `model` and `temperature` for an LLM call, or `doc_uri` for a retriever span).

       ![Span Detail Attributes Tab](<../../_media/span_detail_attributes_tab_new_9209cc_4bb482.png>)
     - **Events**: For spans that raised errors, the exception details and stack traces. For streaming spans, the individual data chunks as they were yielded.
     - Some output fields have a **Markdown toggle** to switch between raw and rendered views when the content is Markdown.
3. **Assessments (right panel)**:

   - Displays the assessments (user feedback or evaluations) logged for the **entire trace** or the **selected span**.
   - Use the **+ Add new assessment** button to log feedback or evaluation scores directly from the UI, which supports manual review and labeling workflows.

   ![Trace Detail Add Assessment](<../../_media/trace_detail_add_assessment_new_ae06fe_489c2b.png>)

**Trace-level information**: The view also surfaces trace-level tags and any assessments logged for the entire trace, visible in the Assessments panel when the root span or no span is selected. These can come from [direct user feedback](<../enrich_traces/_index.md>) or [systematic evaluations](<../eval_monitor.md>).

Tip

To replace the default tabs with a personalized layout that surfaces only the fields, metrics, and feedback controls you care about, [build a custom trace view](<../custom_trace_view.md>).
