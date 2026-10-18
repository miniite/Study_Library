---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/06_Write_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Write results

[← Preview results](<05_Preview_results.md>) · [Export and import a visual data prep file →](<07_Export_and_import_a_visual_data_pr.md>) · section 6/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add an **Output** operator to write your results. The Output operator can write to a Unity Catalog table, publish results as a materialized view, or write a CSV, Excel, or JSON file to a Unity Catalog volume.

1. Open the operator menu and select **Output**, or click **+** next to your last operator and select **Output**.
2. Connect the output handle of your last transformation to the **Output** operator's input handle if not already connected.
3. Double-click the **Output** operator to open its configuration pane.
4. Select an **Output type** and configure the destination. For a table, enter a **Table name**, select the **Output location** (catalog and schema), and select a **Write mode**.
5. Click **Run**.

For the full set of output types and write modes, see [Output](<../built_in_operators/01_Source_and_output.md#output>).

## Schedule or run in production

You can automate your workflows by scheduling them as jobs. Click the **Schedule** button in the top menu to create a scheduled job for your visual data prep, or add the visual data prep to a larger Azure Databricks job as a task.

To move a visual data prep to production, including storing it in Git, deploying it with Declarative Automation Bundles, and parameterizing it across environments, see [Move a visual data prep file to production](<../production.md>).

![LFD Schedule control for automating a visual data prep as a job.](<../../_media/lakeflow_designer_schedule_workflow_1a31_9da4eb.png>)
