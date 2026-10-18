---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/trigger_table_update/02_Add_a_table_update_trigger"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when source tables are updated - Add a table update trigger

[← How table update triggers work](<01_How_table_update_triggers_work.md>) · [Table update triggers with file events →](<03_Table_update_triggers_with_file_ev.md>) · section 2/5 of [Trigger jobs when source tables are updated](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Trigger a Lakeflow Job run when source tables are updated, so jobs run when new data is ready without a continuously running cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update](https://learn.microsoft.com/en-us/azure/databricks/jobs/trigger-table-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a table update trigger to an existing job:

1. In the left navigation of your workspace, click **Jobs & Pipelines**.
2. In the list of jobs, click the name of the job to which you want to add a trigger.
3. On the right pane, under **Schedules & Triggers**, click **Add trigger**.
4. In Trigger type, select **Table update**.
5. Under **Tables**, add the tables you want to monitor for updates.

   If you select more than one table, configure an option under **Trigger when** to specify if you want a job run to be triggered when **All tables are updated** or when **Any table is updated**.
6. (Optional) Configure advanced options, by clicking **Advanced**.

   - **Minimum time between triggers in seconds**: The minimum time to wait to trigger a run after a previous run completes. Tables updated during this period trigger a run only after the waiting time expires. Azure Databricks waits this amount of time before triggering a run, even if monitored tables are updated.
   - **Wait after last change in seconds**: The time to wait to trigger a run after a table update. Additional table updates during this period reset the timer. This setting can be used when table updates come in batches, and the whole batch needs to be processed after all tables are updated.

   Note

   If both options are used, then the trigger waits the minimum time between triggers, and then waits the set amount of time after the last change. For example, if you have a minimum time of 120 seconds, and a wait after last changes of 60 seconds, then it does not trigger the run until at least 120 seconds has elapsed, even if a table update happens within the first 60 seconds. Additionally, if one update comes in at 5 seconds, and then another at 115 seconds, then the wait after last change means that a run does not get triggered until after 175 seconds.
7. To validate the configuration, click **Test trigger**.
8. Click **Save**.

Note

You can also configure table update triggers from the [Jobs API](https://docs.databricks.com/api/workspace/jobs). Add a `trigger` object to a `jobs/create`, `jobs/update`, or `jobs/reset` operation.

To edit, pause, or remove this trigger later, use the **Schedules & Triggers** section of the **Job details** pane. See [Manage existing triggers](<../triggers.md#manage>).

## Add a trigger to OpenSharing and system tables

In addition to local tables, you can configure table update triggers to monitor data shared with your workspace through [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) and [system tables](<../../25_Administration/system_tables/_index.md>). For example, you can trigger a job whenever new billing records land in a system table, or whenever a provider updates a shared table.

You can trigger on the following shared objects:

- OpenSharing tables
- OpenSharing views
- OpenSharing metric views
- OpenSharing materialized views
- OpenSharing streaming tables
- System tables

Follow the steps in [Add a table update trigger](#add-a-table-update-trigger) and select the shared tables, views, or system tables you want to monitor.
