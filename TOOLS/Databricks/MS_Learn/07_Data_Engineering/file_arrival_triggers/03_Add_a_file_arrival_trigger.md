---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/file_arrival_triggers/03_Add_a_file_arrival_trigger"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Trigger jobs when new files arrive - Add a file arrival trigger

[← Requirements](<02_Requirements.md>) · [Control how often runs are triggered →](<04_Control_how_often_runs_are_trigger.md>) · section 3/6 of [Trigger jobs when new files arrive](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Trigger a Lakeflow Job run when new files arrive in a Unity Catalog external location or volume, useful when data arrives on an irregular schedule.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers](https://learn.microsoft.com/en-us/azure/databricks/jobs/file-arrival-triggers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To add a file arrival trigger to a job:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.
4. In the **Job details** pane on the right, click **Add trigger**.
5. In **Trigger type**, select **File arrival**.
6. In **Storage location**, enter the URL of the root or a subpath of a Unity Catalog external location or the root or a subpath of a Unity Catalog volume to monitor.
7. (Optional) Configure advanced options (**Minimum time between triggers in seconds** and **Wait after last change in seconds**) to control how often runs are triggered. For setup examples, see [Control how often runs are triggered](#control-run-frequency).
8. To validate the configuration, click **Test connection**.
9. Click **Save**.

To edit, pause, or remove this trigger later, use the **Schedules & Triggers** section of the **Job details** pane. See [Manage existing triggers](<../triggers.md#manage>).
