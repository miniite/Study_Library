---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh/06_Incrementalization_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views - Incrementalization insights

[← Support for materialized view incremental refresh](<05_Support_for_materialized_view_incr.md>) · [Determine the refresh type of an update →](<07_Determine_the_refresh_type_of_an_u.md>) · section 6/8 of [Incremental refresh for materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you develop a pipeline in the [pipeline editor](<../multi_file_editor/_index.md>) or monitor a pipeline update, the **Tables** panel includes an **Incrementalization** column that shows how each materialized view was processed in the latest update:

| Status | Description |
| --- | --- |
| **Incremental** | The materialized view was incrementally refreshed. |
| **Full recompute** | The materialized view was fully recomputed. |
| **No change** | No source data changes were detected, so the materialized view was not updated. |

When Azure Databricks detects a problem that prevented a materialized view from incrementally refreshing, or that might prevent it in a future update, and has a recommended fix, a ![Lightbulb icon.](<../../_media/lightbulbicon_04d482_d56f3a.svg>) insight appears next to the status. Select it to open the **Issues** panel filtered to that materialized view. Each insight explains the cause and recommends a fix. Common fixes include:

- Enable [row tracking](<../../21_Tables/row_tracking.md>) or [deletion vectors](<../../21_Tables/deletion_vectors.md>) on the source tables. See [Optimize materialized views](#optimize-mv).
- Rewrite an unsupported operator in the materialized view definition. See [Support for materialized view incremental refresh](#enzyme-support).
- Configure the pipeline to use [serverless](<../serverless.md>) compute.

Insights can appear even when the status is **No change** or for a [dry run](<../updates/_index.md>), so you can fix issues before they affect an update. An insight can also take you to the relevant line in your source code. From the monitoring UI, this opens the pipeline editor at that line. Insights cover common issues that prevent incremental refresh. The absence of an insight does not guarantee that a materialized view can incrementally refresh.

You can also ask Genie Code why a materialized view is not refreshing incrementally, and it'll explain and fix the issues. See [Use Genie Code for pipeline development](<../de_agent/_index.md>).

Incrementalization insights also appear in the [query profile](<../../09_Data_warehousing/query_profile/_index.md>) for a materialized view refresh, for both pipeline and standalone materialized views. The query profile shows why a refresh fell back to a full recompute, including source table settings and unsupported query operators, and lets you select **Optimize** to open Genie Code in the relevant editor to address the issue. See the `FLOW_FULL_RECOMPUTE` insight in [FLOW\_FULL\_RECOMPUTE](<../../09_Data_warehousing/performance_insights/_index.md>).

To get the same information programmatically, or to review earlier updates, query the event log as described in the following section.
