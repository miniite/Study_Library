---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/import_export"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/import-export"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Export, import, or replace a dashboard

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/import-export)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to export, import, and replace dashboards across workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/import-export](https://learn.microsoft.com/en-us/azure/databricks/dashboards/automate/import-export); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can export and import dashboards as files to facilitate the sharing of editable dashboards across different workspaces. To transfer a dashboard to a different workspace, export it as a file and then import it into the new workspace. You can also replace dashboard files in place. That means that when you edit a dashboard file directly, you can upload that file to the original workspace and overwrite the existing file while maintaining the existing sharing settings.

The following sections explain how to export and import dashboards in the UI. You can also use the Databricks API to import and export dashboards programmatically. See [POST /api/2.0/workspace/import](https://docs.databricks.com/api/workspace/workspace/import).

## Export a dashboard file

To export a dashboard file:

1. Open a draft dashboard.
2. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the screen's upper-right corner.
3. Click **File actions** > **Export**.

When the export succeeds, a `.lvdash.json` file is saved to your web browser's default download directory.

## Import a dashboard file

- From the dashboards listing page, click ![Blue Down Caret](<../_media/down_caret_blue_c2ce77_1e0295.png>)**> Import dashboard from file**.
- Click **Choose file** to open your local file dialog, then select the `.lvdash.json` file you want to import.
- Click **Import dashboard** to confirm and create the dashboard.

The imported dashboard is saved to your user folder. If an imported dashboard with the same name already exists in that location, the conflict is automatically resolved by appending a number in parentheses to create a unique name.

## Replace a dashboard from a file

To replace a dashboard from a file:

1. Open a draft dashboard.
2. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the screen's upper-right corner.
3. Click **File actions** > **Replace**.
4. Click **Choose file** to open the file dialog and select the `.lvdash.json` file to import.
5. Click **Overwrite** to overwrite the existing dashboard.

## Edit a dashboard file

The serialized `lvdash.json` file that you have after exporting a dashboard includes complete query syntax and widget settings. In some cases, such as editing an automatically generated page or widget `name` value, it's useful to be able to edit this file directly.

![A serialized dashboard file with showing page and widget values.](<../_media/serialized_page_widget_b4a444_14a8c8.png>)

To edit automatically generated page and widget ID values:

1. Export the draft dashboard and open the `.lvdash.json` file in a text editor.
2. Edit the `name` values associated with the page and widget. Save the file.
3. Import the file to your workspace and republish.

Note

The `name` value in the JSON file is separate from the `displayName` field, which defines the page name shown in the UI.
