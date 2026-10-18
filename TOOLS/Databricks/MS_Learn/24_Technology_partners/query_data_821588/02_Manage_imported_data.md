---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/query_data_821588/02_Manage_imported_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Azure Databricks data in Google Sheets - Manage imported data

[← Prerequisites + Choose an import method](<01_Prerequisites_Choose_an_import_met.md>) · [overview ↑](<_index.md>) · section 2/2 of [Query Azure Databricks data in Google Sheets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Query Azure Databricks data in Google Sheets by selecting tables, writing SQL queries, adding parameters, creating pivot tables, and reusing templates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/query-data](https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage the data you import from Azure Databricks, do the following:

1. Click the **Saved imports** tab in the connector sidebar.
2. To manually refresh imported data:

   - **Refresh a single import**: Click the refresh icon next to the query name.
   - **Refresh all imports**: Click the refresh icon at the top of the **Saved imports** tab, next to the calendar icon.

   To automatically refresh imports on a recurring schedule, see [Schedule data refreshes in Google Sheets](<../schedule_refresh_6726da.md>).
3. To see which sheet an import is connected to, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) **> Go to Sheet** next to the query name.
4. To edit an import, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) **> Edit** next to the query name.
5. To delete an import, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) **> Delete** next to the query name. This deletes the query, not the data imported into Google Sheets. You must manually delete imported data.

![Manage imported Databricks data in Google Sheets](<../../_media/manage_import_140c0a_9a2cce.png>)

## Sharing implications

The add-on does not impact your ability to share your Google Sheet. However, the way you share the file impacts the actions that your recipients can take using the add-on.

- Recipients with the Viewer or Commenter role can't access the add-on.
- Recipients with the Editor role and equivalent data asset access can use the add-on with their Google account. They can use the connector just like the owner.
- Recipients with the Editor role and the same access to the underlying resources can refresh the imports if they are logged in to the same Azure Databricks workspace.

## Move imported data

Move imported tables using the standard copy-and-paste or cut-and-paste commands:

- Copy and paste duplicates the table data.
- Cut and paste moves the imported table.

Azure Databricks doesn't prevent you from exporting the table data.

## Limitations

- Renaming or deleting a sheet that is attached to an existing import prevents you from refreshing the import. To fix this, do *one* of the following:

  - Recreate the sheet with the exact same name.
  - Create a new import by choosing **Select a Query** as the source, reusing the import, and clicking **Save as New**.
- If two queries map to the same or overlapping ranges, the add-on displays the results of the most recently executed query. This overwrites previously imported data.
- When you import a template, a query whose parameter points to a cell isn't run automatically. The connector saves the query and prompts you to configure the parameter before you run it. See [Templates in Google Sheets](<../templates.md>).

## Next steps

- [Schedule data refreshes in Google Sheets](<../schedule_refresh_6726da.md>)
