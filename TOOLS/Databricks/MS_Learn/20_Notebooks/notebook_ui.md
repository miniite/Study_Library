---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_ui"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-ui"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Customize Azure Databricks notebook appearance

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-ui)

<!-- explainer:start -->
> **From Microsoft Learn** - Customize the appearance of Databricks notebooks: adjust font size, show line numbers, wrap lines, remove cell margins, and switch the workspace to dark mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-ui](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can customize the appearance of your Azure Databricks notebook with several settings: remove cell margins, add line numbers, wrap lines, and adjust font size. You can also switch the workspace between a light and dark theme.

## Adjust editor font size

You can adjust the editor font size in **Developer Settings**. This setting applies to the notebook, SQL, and file editors.

1. Click your username at the upper-right of your workspace, then click **Settings** in the drop-down list.
2. In the **Settings** sidebar, select **Developer**.
3. In the **Editor font size** setting, select the font size.

To increase the font size from inside the notebook, SQL, or file editor, press `Option + Plus sign (+)` (Mac) or `Alt + Plus (+)` (Windows/Linux). To decrease the font size, press `Option + Minus sign (-)` (Mac) or `Alt + Minus (+)` (Windows/Linux). This change updates the **Editor font size** developer setting.

## Remove cell margins

You can expand or minimize margins by clicking **View > Notebook layout** in the notebook menu.

![notebook menu](<../_media/notebook_menu_6a8f27_44a1e0.png>)

## Line and command numbers

To show or hide line numbers or command numbers, select **Line numbers** or **Command numbers** from the **View** menu. For line numbers, you can also use the keyboard shortcut **Control+L**. When a cell is in an error state, line numbers are displayed regardless of the selection.

If you turn on line or command numbers, Databricks saves your preference and shows them in all of your other notebooks for that browser.

## Line wrapping

You can turn on or turn off line wrapping in notebook cells, allowing text to either wrap onto multiple lines or remain on a single line with horizontal scrolling.

1. In the upper-right corner of any page, click your profile photo, then click **Settings**.
2. Click **Developer settings** > **Wrap lines**.

## View notebooks in dark mode

Dark mode is a workspace-wide theme preference. When you turn it on, it applies to the entire Azure Databricks workspace UI, not only your notebooks.

To set the theme from a notebook, select **View > Workspace theme**, then select one of the following: **Light theme**, **Dark theme**, or **Use system default settings**.

You can also set the theme from your user settings. See [Change the workspace theme](<../05_Workspace_UI/navigate_workspace.md#interface-theme>).

### HTML outputs in dark mode

When your workspace uses the dark theme, Azure Databricks automatically adapts the colors of HTML outputs rendered with `displayHTML` so that content designed for a light background stays legible against the dark notebook surface. Azure Databricks inverts the light and dark tones of the output while preserving the original hues, so colored elements keep their intended color instead of shifting to a different one.

### Switch a single output to light mode

To view an individual output with its original light-mode colors, hover over the output in dark mode, then click the **light mode** (sun) icon in the upper-right corner of the output. Click the icon again to return the output to dark mode. This setting applies only to that output, and it resets when you reload the notebook.

![Light mode toggle in the upper-right corner of a notebook output](<../_media/output_light_mode_toggle_ade5ef_09a31c.png>)

### Exclude elements from dark mode with the `nodarkmode` class

If part of your HTML must always render with its original colors, such as a photograph or a brand color, add the `nodarkmode` class to those elements. Azure Databricks leaves elements with this class unchanged when it adapts the output for dark mode:

```python
displayHTML("""
  <p>This text adapts to dark mode.</p>
  <img class="nodarkmode" src="https://example.com/logo.png" alt="Company logo" />
""")
```

## Browse data

To explore tables and volumes available to use in the notebook, click ![notebook data icon](<../_media/notebook_data_icon_98a6fd_5b5623.png>) on the left side of the notebook to open the schema browser. See [Browse data](<notebook_editor/06_Browse_data.md#browse-data>) for more details.

## Additional resources

- [Organize Databricks notebook cells](<notebook_cells.md>)
- [Add images, equations, and other media](<notebook_media.md>)
