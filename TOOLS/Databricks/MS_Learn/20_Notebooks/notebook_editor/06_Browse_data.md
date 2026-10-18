---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_editor/06_Browse_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Databricks notebook and file editor - Browse data

[← Change shortcut for multicursor and column selection](<05_Change_shortcut_for_multicursor_an.md>) · [Personalized autocomplete →](<07_Personalized_autocomplete.md>) · section 6/9 of [Navigate the Databricks notebook and file editor](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Navigate the Databricks notebook and file editor: command palette, find and replace, variable inspection, code folding, and personalized autocomplete.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the schema browser to explore Unity Catalog objects available for the notebook. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) at the left side of the notebook to open the schema browser.

The **For you** button displays only those objects that you've used in the current session or previously marked as a Favorite.

As you type text into the **Filter** box, the display changes to show only those objects that contain the text you type. Only objects that are currently open or have been opened in the current session appear. The **Filter** box doesn't do a complete search of the catalogs, schemas, tables, and volumes available for the notebook.

To open the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu, hover the cursor over the object's name as shown:

![kebab menu in schema browser](<../../_media/schema_browser_kebab_35c28a_61e20c.png>)

If the object is a table, you can do the following:

- Automatically create and run a cell to display a preview of the data in the table. Select **Preview in a new cell** from the kebab menu for the table.
- View a catalog, schema, or table in Catalog Explorer. Select **Open in Catalog Explorer** from the kebab menu. A new tab opens showing the selected object.
- Get the path to a catalog, schema, or table. Select **Copy … path** from the kebab menu for the object.
- Add a table to Favorites. Select **Add to favorites** from the kebab menu for the table.

If the object is a catalog, schema, or volume, you can copy the object's path or open it in Catalog Explorer.

To insert a table or column name directly into a cell:

1. Click your cursor in the cell at the location you want to enter the name.
2. Move your cursor over the table name or column name in the schema browser.
3. Click the double arrow ![Chevron double right icon.](<../../_media/chevrondoublerighticon_32bea6_458d00.svg>) that appears at the right of the object's name.

## Use web terminal and Databricks CLI

To open the web terminal in a notebook, click the terminal icon ![Terminal icon.](<../../_media/terminalicon_19ab69_20e65d.svg>) at the bottom of the right sidebar.

In Databricks Runtime 15.0 and above, you can use the Databricks CLI from the web terminal in a notebook. See [Run shell commands in Azure Databricks web terminal](<../../18_Compute/web_terminal.md>) for requirements and usage information.

You can't use the CLI from a notebook cell. In a notebook, commands like `%sh databricks ...` don't work with Databricks Runtime 15.0 or above.
