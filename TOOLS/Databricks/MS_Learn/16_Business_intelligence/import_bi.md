---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/import_bi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/import-bi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import BI files using Genie Code

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/import-bi)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Genie Code to migrate Tableau or Power BI files, one at a time or in bulk, into AI/BI dashboards with metric views that mirror business logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/import-bi](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/import-bi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add a Tableau or Power BI file to Genie Code and it builds an AI/BI dashboard that replicates your visualizations, connected to [metric views](<local_metric_views.md>) that mirror the underlying business logic. When migration tooling detects relationships in the source file, it also creates the corresponding [dashboard relationships](<dashboard_relationships/_index.md>) in the new dashboard. You can [import one file at a time](#upload-a-file) or [import multiple files in bulk](#bulk-import).

## Requirements

**Import from External BI to AI/BI** requires partner-powered AI features enabled for both the account and workspace. See [Partner-powered AI features](<../11_Genie/partner_powered.md>).

## Import one file at a time

You can import a Tableau or Power BI file (`.twb`, `.twbx`, `.tds`, `.tdsx`, or `.pbit`) by uploading it directly into the Genie Code chat or by referencing a file stored in a Unity Catalog volume. For help exporting files, see [Tableau export documentation](https://help.tableau.com/current/pro/desktop/en-us/export.htm) or [Power BI report templates](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-templates).

### Start from the dashboard list page

1. Click ![Dashboards Icon](<../_media/dashboards_icon_fd6c9c_22cb8b.png>) **Dashboards** in the sidebar to open the dashboard list page.
2. Click the arrow next to **Create dashboard**, then select **Import from Tableau** or **Import from Power BI**.
3. Attach your Tableau or Power BI file.

![The Create dashboard menu shows the Import from Tableau and Import from Power BI options.](<../_media/import_bi_create_menu_444933_a76b3c.png>)

This creates a new AI/BI dashboard and opens Genie Code to build it from your file.

### Prompt

1. Open Genie Code from [full page Genie Code](<../11_Genie/navigate_genie_code/_index.md>) or from a draft AI/BI dashboard.
2. Ask Genie Code to import a Tableau or Power BI file, or type `/importBI`. In a draft dashboard, you can also click **Import from a BI tool** in a new chat.
3. Attach your file to the chat, or reference a file in a Unity Catalog volume by its path. For example:

   ```text
   /importBI @/Volumes/my_catalog/my_schema/my_volume/sales_workbook.twb
   ```

When you start from full page Genie Code, it opens a new draft AI/BI dashboard and continues the import there.

Note

Direct file uploads have a 100 MB size limit. For larger files, upload your file to a Unity Catalog volume first, then reference it by its path. You can also unzip a `.twbx` file and upload the extracted `.twb` file instead.

To import only the data model from a file, create a new, empty Unity Catalog metric view, open Genie Code, and type `/importBI`. See [Use Genie Code to import a Tableau or Power BI file](<../27_Unity_Catalog/bi_tools.md#genie-code>).

## Import multiple files in bulk

To migrate more than one report at a time, ask Genie Code to import your Tableau or Power BI files in a single request. Genie Code starts a separate background run for each file, and each run creates its own AI/BI dashboard and metric views. Because the runs happen in the background, you can close the browser tab or keep working while they finish.

![The Bulk import started card shows three Tableau workbooks with a Completed status.](<../_media/bulk_import_bi_bcf6af_d20426.png>)

1. Upload your Tableau or Power BI files to a Unity Catalog volume. Bulk import doesn't support direct file uploads to the chat. If a Tableau workbook uses a published data source, export the data source file (`.tds` or `.tdsx`) and upload it with the workbook.
2. Open Genie Code. You can start from [full page Genie Code](<../11_Genie/navigate_genie_code/_index.md>), from the dashboard list page, or from a draft AI/BI dashboard.
3. Ask Genie Code to import the files. Either list each file path or name the volume that contains them. For example:

   ```text
   Import all Tableau workbooks in /Volumes/main/bi_migration/tableau_files into AI/BI dashboards.
   ```

   You can also include instructions that apply to every file. For example, to migrate only the data models, ask Genie Code to create only the metric views.
4. Confirm the list of files that Genie Code finds. Genie Code automatically pairs each Tableau workbook (`.twb` or `.twbx`) with its related data source files. If Genie Code can't tell which files belong together, it asks you.
5. When prompted, enter the target Unity Catalog catalog and schema where Genie Code should create views, including metric views. Genie Code doesn't choose a default location for you.
6. Review the prompt and the list of files, then approve the bulk import to start the runs.

A bulk import can include between 2 and 100 files and supports the same file types as single-file import.

### Track a bulk import

After the bulk import starts, a **Bulk import started** card in the chat shows how many runs have finished and how many are in each status, such as completed, in progress, needing approval, or failed.

From the card, you can:

- Click a file name to open the Genie Code conversation for that run in a new tab, where you can review and refine the result.
- Click **Cancel run** to stop a single run, or **Cancel active runs** to stop all runs that are still active. Canceling doesn't affect runs that already completed.

To check progress later, reopen the chat where you started the bulk import from ![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) **Chat history**, then ask Genie Code for the bulk import status. See [Work with multiple chats as tabs](<../11_Genie/navigate_genie_code/_index.md>).

## Promote metric views to Unity Catalog

The type of metric view that Genie Code creates for the measures and dimensions in your file depends on the source:

- **Power BI**: Genie Code creates Unity Catalog metric views, and reuses existing Unity Catalog metric views that already match your data model.
- **Tableau**: Genie Code creates local metric views scoped to the new dashboard, unless a matching Unity Catalog metric view already exists.

To override the default, tell Genie Code which type of metric view you want in your prompt. For example, ask Genie Code to create Unity Catalog metric views when you import a Tableau file.

Local metric views can be referenced only within the dashboard where they were created. Unity Catalog metric views are reusable across dashboards, Genie Agents, and notebooks, and get full Unity Catalog governance: access controls, lineage, and discoverability. Databricks recommends promoting local metric views to Unity Catalog after you finish iterating on them.

For instructions, see [Export to a Unity Catalog metric view](<local_metric_views.md#export-to-uc>).

## Best practices

Follow these practices to get the most accurate results when you migrate a BI file with Genie Code:

- **Always provide a screenshot**: Genie Code migrates best when it can validate layout and numbers against a high-quality reference image.
- **Expect to work with the agent conversationally**: Like any other agent, you can guide Genie Code and push back for better quality and accuracy.
- **Promote finished data models to Unity Catalog**: This lets future migrations that use the same or similar data models reuse your work. See [Promote metric views to Unity Catalog](#promote-to-uc).
- **Keep the browser tab open during a single-file import**: Don't close the tab or go to a different part of the workspace while Genie Code is running. This interrupts the migration agent and leaves an unfinished result. [Bulk imports](#bulk-import) run in the background and don't require an open tab.
