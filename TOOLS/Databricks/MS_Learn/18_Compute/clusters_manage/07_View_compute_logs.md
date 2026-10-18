---
id: "TOOLS/Databricks/MS_Learn/18_Compute/clusters_manage/07_View_compute_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage classic compute - View compute logs

[← Compute autostart for jobs and JDBC/ODBC queries](<06_Compute_autostart_for_jobs_and_JDB.md>) · [Compute metrics →](<08_Compute_metrics.md>) · section 7/9 of [Manage classic compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn how to manage Azure Databricks compute, including displaying, editing, starting, terminating, deleting, controlling access, and monitoring performance and logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage](https://learn.microsoft.com/en-us/azure/databricks/compute/clusters-manage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides three kinds of logging of compute-related activity:

- Compute event logs, which capture compute lifecycle events like creation, termination, and configuration edits.
- Apache Spark driver and worker log, which you can use for debugging.
- Compute init-script logs, which are valuable for debugging init scripts.

This section discusses compute event logs and driver and worker logs. For details about init-script logs, see [Init script logging](<../logs.md>).

### Compute event logs

The compute event log displays important compute lifecycle events that are triggered manually by user actions or automatically by Azure Databricks. Such events affect the operation of a compute as a whole and the jobs running in the compute.

For supported event types, see the [Clusters API](https://docs.databricks.com/api/workspace/clusters) data structure.

Events are stored for 60 days, which is comparable to other data retention times in Azure Databricks.

#### View a compute's event log

To view the compute's event log, select the **Event log** tab on the compute details pages.

For more information about an event, click its row in the log, then click the **JSON** tab for details.

#### Download the event log

To export the events, click **Download** in the top-right corner of the event log table, then select **Download CSV** or **Download Excel**. The export includes the events that match the current filters and sort order, up to a maximum of 10,000 rows. The button is disabled when no events match the current filters.

### Compute driver and worker logs

The direct print and log statements from your notebooks, jobs, and libraries go to the Spark driver logs. You can access these log files from the **Driver logs** tab on the compute details page. Click the name of a log file to download it.

These logs have three outputs:

- Standard output
- Standard error
- Log4j logs

To view Spark worker logs, use the **Spark UI** tab. You can also [configure a log delivery location](<../configure/_index.md>) for the compute. Both worker and compute logs are delivered to the location you specify.
