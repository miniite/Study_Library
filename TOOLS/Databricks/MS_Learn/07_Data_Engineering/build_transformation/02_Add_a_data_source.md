---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_transformation/02_Add_a_data_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a visual data prep in Lakeflow Designer - Add a data source

[← Requirements](<01_Requirements.md>) · [Add and configure operators →](<03_Add_and_configure_operators.md>) · section 2/8 of [Create a visual data prep in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Lakeflow Designer visual data prep: add a data source, chain operators on the canvas, preview results, write to Unity Catalog, and schedule as a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation](https://learn.microsoft.com/en-us/azure/databricks/designer/build-transformation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every visual data prep starts with one or more data sources. The **Source** operator represents a data source on the canvas.

To add a data source:

1. Add a Source operator. From the welcome screen, click **Select source operator**. From the canvas, open the operator menu and select **Source**.
2. In the **Source** configuration pane, choose how to bring in your data:
   - Select an existing table.
   - Upload a local CSV or Excel file.
   - Create a table from a file.
   - Import from Google Drive or SharePoint.
3. Select or configure your data source. The Source operator appears on the canvas.

You can also drag and drop a CSV or Excel file directly onto the canvas to quickly create a Source operator.

To change the source later, open the Source operator and click **Select a new data source**. Changing the source invalidates the output cache for all downstream operators.

For the full details on each ingestion option, see [Ingest data into Lakeflow Designer](<../ingest_data.md>).
