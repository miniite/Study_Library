---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/schedule_refreshes/02_Track_the_status_of_a_refresh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Schedule refreshes - Track the status of a refresh

[← Create a schedule](<01_Create_a_schedule.md>) · [Timeouts for refreshes →](<03_Timeouts_for_refreshes.md>) · section 2/5 of [Schedule refreshes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Schedule refreshes for standalone materialized views and streaming tables by time, on upstream updates with `TRIGGER ON UPDATE`, or through a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/schedule-refreshes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view the status of a refresh by viewing the pipeline in the Pipelines UI or by viewing the **Refresh Information** returned by the `DESCRIBE EXTENDED` command for the dataset.

```sql
DESCRIBE TABLE EXTENDED <table-name>;
```

Alternately, you can view the dataset in Catalog Explorer and see the refresh status there:

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. In the Catalog Explorer tree at the left, open the catalog and select the schema where your dataset is located.
3. Open the **Tables** item under the schema you selected, and click the streaming table or materialized view.

From here, you can use the tabs under the dataset name to view and edit information about the dataset, including:

- Refresh status and history
- The table schema
- Sample data (requires an active compute)
- Permissions
- Lineage, including tables and other pipelines that this dataset depends on
- Insights into usage
- Monitors that you have created for this dataset

## Stop an active refresh

To stop an active refresh in the Azure Databricks UI, in the **Pipeline details** page click **Stop** to stop the pipeline update. You can also stop the refresh with the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) or the [POST /api/2.0/pipelines/{pipeline\_id}/stop](https://docs.databricks.com/api/workspace/pipelines/stop) operation in the Pipelines REST API.

## View the history of runs for a scheduled refresh

If you open your dataset in Catalog Explorer, the details pane on the right side of the workspace shows the **Refresh schedule**. Clicking the schedule (for example, the **Every 1 hour**) link takes you to the job page for the (system managed) job that runs the schedule. You can see the history of runs, including a graph of the last 48 hours of runs, including success or failure and time taken. You can click a specifc run to get more details.

You can't edit this system managed job. To make changes to the schedule, edit the definition of the pipeline with `CREATE OR REFRESH` or with `ALTER`. See [Modify an existing schedule or trigger](#edit-schedule).
