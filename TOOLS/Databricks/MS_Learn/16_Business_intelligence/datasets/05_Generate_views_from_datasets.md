---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/datasets/05_Generate_views_from_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage dashboard datasets - Generate views from datasets

[← View the results table](<04_View_the_results_table.md>) · [Write multi-statement queries →](<06_Write_multi_statement_queries.md>) · section 5/6 of [Create and manage dashboard datasets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to create and manage dashboard datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can generate materialized views and metric views from your datasets to maintain consistency across your workspace.

### Export a dataset as a materialized view

You can export any dataset as a materialized view. Materialized views cache query results and refresh them on a specified schedule, which can reduce query execution time when the same data is accessed repeatedly. See [Materialized views](<../../07_Data_Engineering/materialized_views.md>).

To export a dataset as a materialized view:

1. Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the dataset you want to export.
2. Select **Export to Materialized View**.
3. In the **Export to Materialized View** panel, use the catalog and schema drop-down selectors to choose where the materialized view is stored. This affects who can access and use the materialized view. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).
4. (Optional) Select the SQL warehouse that runs the materialization.
5. (Optional) Enter a name for the materialized view. By default, the dataset title is converted to a valid materialized view name.
6. (Optional) Configure the refresh schedule and other materialized view settings.
7. Click **Create**.

The materialized view is created in the specified Unity Catalog location and can be used by other dashboards and queries across your workspace.

Note

By default, the materialized view is added to the dashboard when you create it. To create a materialized view that is not added to the dashboard, turn off **Add materialized view to dashboard** near the bottom of the **Export to Materialized View** panel.

### Export as a metric view

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

[Metric views](<../../27_Unity_Catalog/metric_views.md>) abstract complex business logic into a centralized definition, allowing organizations to define key performance indicators once and use them consistently across various reporting surfaces.You can export a dataset as a metric view or use Genie Code to help create a metric view. If measures and dimensions have been defined for the existing dataset, they automatically appear in the generated metric view definition.

#### Export a dataset as a metric view

To export a dataset as a metric view:

1. Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) to the right of the dataset you want to export as a metric view.
2. In the **Create Metric View** panel, use the catalog and schema drop-down selectors to choose the schema and catalog where the metric view is stored. This affects who can access and use the metric view. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).
3. (Optional) Enter a name for the metric view. By default, the dataset title is converted to a valid metric view name based on naming requirements.
4. (Optional) Edit the metric view by adjusting the generated content in the **YAML definition** section.
5. Click **Save**.

Note

By default, the metric view is added to the dashboard when you create it. To create a metric view that is not added to the dashboard, turn off **Add metric view to dashboard** near the bottom of the **Create Metric View** panel.

#### Create a metric view using Genie Code

Create a metric view from a dataset using Genie Code:

1. Click the ![Genie code color icon.](<../../_media/sparklecoloricon_f8d86f_2c2b51.svg>) Genie Code icon in the left sidebar of the dataset editor. Then, click **Export to Metric View**.

![Genie Code icon is highlighted in the dataset editor.](<../../_media/dataset_assistant_78f614_4942c5.png>)

1. Enter a description of the metric view you want to create.
2. Genie Code returns a sample metric view definition and briefly explains the dimensions and measures defined in it.
3. Click **Open metric view editor** to edit and save the metric view.

See [Create a metric view](<../../27_Unity_Catalog/create/_index.md>) for more details about creating a metric view.

## Custom calculations

Custom calculations offer a way to apply calculations to an existing dataset without modifying the SQL that creates the dataset. To learn more about creating and using custom calculations, see [What are custom calculations?](<../custom_calculations/_index.md>).
