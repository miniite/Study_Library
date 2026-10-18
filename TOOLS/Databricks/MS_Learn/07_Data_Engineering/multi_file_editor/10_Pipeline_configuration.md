---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/multi_file_editor/10_Pipeline_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug ETL pipelines with the Lakeflow Pipelines Editor - Pipeline configuration

[← Execution insights](<09_Execution_insights.md>) · [Monitoring pipelines →](<11_Monitoring_pipelines.md>) · section 10/13 of [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - Develop and debug pipelines in the Lakeflow Pipelines Editor, an IDE with a multi-file code editor, pipeline graph, data previews, and selective execution.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor](https://learn.microsoft.com/en-us/azure/databricks/ldp/multi-file-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can configure your pipeline from the pipeline editor. You can make changes to the pipeline settings, schedule, or permissions.

Each of these can be accessed from a button in the header of the editor, or from icons on the asset browser (the left sidebar).

- **Settings** (or choose ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) in the asset browser):

  You can edit settings for the pipeline from the settings panel, including general information, root folder and source code configuration, compute configuration, notifications, advanced settings, and more.
- **Schedule** (or choose ![Calendar clock icon.](<../../_media/calendarclockicon_2c67dc_428f59.svg>) in the asset browser):

  You can create one or more schedules for your pipeline from the schedule dialog. For example, if you want to run it daily, you can set that here. It creates a job to run the pipeline on the schedule you choose. You can add a new schedule or remove an existing schedule from the schedule dialog.
- **Share** (or, from the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu in the asset browser, choose ![Share icon.](<../../_media/shareicon_cf8f5d_a4941d.svg>)):

  You can manage permissions on the pipeline for users and groups from the pipeline permissions dialog.

### Event Log

You can publish the event log for a pipeline to Unity Catalog. By default, the event log for your pipeline is shown in the UI, and accessible for querying by the owner.

1. Open **Settings**.
2. Click the ![Chevron right icon.](<../../_media/chevronrighticon_877cc0_fdf6d5.svg>) arrow next to **Advanced settings**.
3. Click **Edit advanced settings**.
4. Under **Event logs**, click **Publish to catalog**.
5. Provide a name, catalog, and schema for the event log.
6. Click **Save**.

Your pipeline events are published to the table you specified.

To learn more about using the pipeline event log, see [Query the event log](<../monitor_event_logs/01_Query_the_event_log.md#query-the-event-log>).

### Pipeline environment

You can create an environment for your source code by adding dependencies in **Settings**.

1. Open **Settings**.
2. Under **Pipeline environment**, click **Edit environment**.
3. Click **Add dependency** to add a dependency, as if you were adding it to a `requirements.txt` file. For more information about dependencies, see  [Add dependencies to the notebook](<../../18_Compute/dependencies/_index.md>).

Databricks recommends that you pin the version with `==`. See [PyPI package](<../../18_Compute/package_repositories.md#pypi-libraries>).

The environment applies to all source code files in your pipeline.

### Notifications

You can add notifications using the **Pipeline settings**.

1. Open **Settings**.
2. In the **Notifications** section, click **Add notification**.
3. Add one or more email addresses and the events you want them to be sent.
4. Click **Add notification**.

Note

Create custom responses to events, including notifications or custom handling, by using Python [event hooks](<../event_hooks.md>).
