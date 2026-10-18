---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitoring_ui/02_Debug_a_failed_pipeline_update"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor pipelines in the UI - Debug a failed pipeline update

[← Add email notifications for pipeline events + View pipelines in the UI](<01_Add_email_notifications_for_pipeli.md>) · [View streaming metrics →](<03_View_streaming_metrics.md>) · section 2/3 of [Monitor pipelines in the UI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Monitor Lakeflow pipelines in the UI: update progress, email notifications, the pipeline graph, dataset details, update history, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitoring-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When an update fails, start at the **Issues** pane in the Lakeflow Pipelines Editor or the bottom pane of the monitoring page. Failed updates surface errors there with a **View logs** button that jumps straight to the relevant event log entries, so you rarely need to search through raw logs by hand.

From there, work through the failure:

- **Identify what failed.** In the **Graph** view, failed tables and flows are highlighted directly on the DAG. Select one to see the error message, and check whether the failure is isolated to a single table or has cascaded to its downstream dependents.
- **Query the event log for the full error.** The UI can truncate messages. The event log's `error` and `details` columns carry the full stack trace and structured context. See [Query the event log](<../monitor_event_logs/_index.md>).
- **Re-run only what failed.** Use **Refresh failed tables** to retry just the failed tables plus anything downstream of them, rather than reprocessing tables that already succeeded. See [Start a pipeline update for failed tables](<../updates/_index.md>).
- **Validate before a full update.** If the failure looks like a code or configuration problem rather than a data problem, run **Validate** first. It re-checks the pipeline graph and source code without materializing data, so you get a fast signal on whether your fix resolves the error before spending compute. See [Check a pipeline for errors without waiting for tables to update](<../updates/_index.md>).
- **Account for retry behavior.** Updates triggered manually from the editor disable automatic retries so you see errors immediately, while updates triggered by a schedule or the API retry recoverable failures automatically. A production failure alert might resolve itself on retry, while the same failure won't during interactive development. See [Update run behavior](<../updates/_index.md>).

Note

If the failure is specifically about an invalid or incompatible streaming checkpoint (common after changing a stateful operation such as `dropDuplicates()` or an aggregation, or after changing a source), a retry alone won't fix it. Recovering requires reprocessing data, either a full refresh or a selective checkpoint reset that replays from a chosen position and preserves existing table data. Because a reset replays source data, downstream writes must be idempotent. See [Recover a pipeline from streaming checkpoint failure](<../recover_streaming/_index.md>).
