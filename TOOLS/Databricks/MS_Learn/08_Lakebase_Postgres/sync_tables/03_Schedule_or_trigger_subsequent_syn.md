---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/03_Schedule_or_trigger_subsequent_syn"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Schedule or trigger subsequent syncs

[← Create a synced table](<02_Create_a_synced_table.md>) · [Check sync status →](<04_Check_sync_status.md>) · section 3/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The initial snapshot runs automatically on creation. For **Snapshot** and **Triggered** modes, subsequent syncs must be triggered explicitly. **Continuous** mode is self-managing.

### Database Table Sync pipeline task

The **Database Table Sync pipeline** task in Lakeflow Jobs runs a synced table's pipeline as a workflow step. Configure the job with a table update trigger or a schedule.

#### Trigger on source table updates

Fires the job when the source Unity Catalog table is updated. With **Triggered** mode, only new changes are applied incrementally, giving near-real-time freshness without the always-on cost of Continuous mode.

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create job** or open an existing job.
3. On the **Tasks** tab, click **+ Add another task type**.
4. Under **Ingestion and Transformation**, select **Database Table Sync pipeline**.
5. In the **Pipeline** field, select the pipeline associated with your synced table.
6. Under **Schedules & Triggers**, click **Add trigger**.
7. Select **Table update** as the trigger type.
8. Under **Tables**, select the source Unity Catalog table to monitor.
9. Click **Save**.

#### Trigger on a schedule

Runs the sync at a fixed cadence. Well-suited for **Snapshot** mode, where a nightly or weekly full refresh is typically the most efficient pattern.

1. Follow steps 1–5 above to add a **Database Table Sync pipeline** task to a job.
2. Under **Schedules & Triggers**, click **Add trigger**.
3. Select **Scheduled** as the trigger type.
4. Set your cron schedule and timezone, then click **Save**.
