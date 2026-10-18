---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/materialization/03_Enable_dataset_materialization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset materialization in AI/BI dashboards - Enable dataset materialization

[← When to use materialization](<02_When_to_use_materialization.md>) · [Limitations →](<04_Limitations.md>) · section 3/5 of [Dataset materialization in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Enable dataset materialization for AI/BI dashboards to pre-compute and store dataset results, so dashboards render faster with fewer warehouse queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization](https://learn.microsoft.com/en-us/azure/databricks/dashboards/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Datasets are selected for materialization by default, but materialization is off for the dashboard until you turn on the **Materialize datasets** option when publishing.

### Choose which datasets to materialize

On the **Data** tab, click the materialization icon next to a dataset to include or exclude it.

![The Data tab showing a green materialization icon on one dataset and a deselected icon on another.](<../../_media/materialize_dataset_icon_40a653_689564.png>)

When you exclude a dataset from materialization, queries against that dataset return live results, while queries against materialized datasets reflect the latest materialization run. When all datasets use the same materialization schedule, widgets have consistent data freshness.

### Publish with materialization

1. Click **Publish** in the draft dashboard.
2. Select **Share data permissions** in the publishing dialog.
3. Turn on the **Materialize datasets** option to materialize the datasets selected on the **Data** tab.
4. Click **Publish**.

![The publish dialog with shared data permissions selected and the Materialize datasets option.](<../../_media/materialize_datasets_toggle_on_c144c9_77cd36.png>)

Turn on the **Materialize datasets** option on each publish.

### Set a refresh schedule

Materialized data refreshes on the dashboard's refresh schedule. Use the [dashboard schedule](<../schedule_subscribe/_index.md>) to adjust the refresh frequency.

If the dashboard has no schedule, publishing with materialization enabled adds a daily refresh schedule. Existing schedules are preserved. Without an active schedule, materialized data does not refresh automatically after creation.

![The dashboard's Schedules panel showing a Datasets materialized badge for the refresh schedule.](<../../_media/materialize_datasets_schedule_d42542_a10560.png>)

## View materialization status

In the published dashboard, open the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu and select **Info**. The sidebar shows each materialized dataset's status and refresh information.

![The published dashboard's kebab menu with the Info option for viewing materialization status.](<../../_media/materialize_datasets_info_sidebar_c1bb30_dc2e93.png>)

![The Info sidebar listing each materialized dataset's status and refresh information.](<../../_media/materialize_datasets_status_dcddd0_b6c9f5.png>)

## Reuse and cleanup

Azure Databricks manages the lifecycle of your materialized data:

- **Reuse across revisions.** If a dashboard is republished by the same user and a dataset is unchanged, the existing materialization will be reused, avoiding wasted compute.
- **Automatic cleanup.** Azure Databricks drops materializations that a published dashboard no longer references, such as after a definition change or an unpublish.

Republishing does not necessarily refresh materialized data.
