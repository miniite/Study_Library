---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/basic_editing/05_Cell_actions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic editing in Databricks notebooks - Cell actions

[← Create cells](<04_Create_cells.md>) · [overview ↑](<_index.md>) · section 5/5 of [Basic editing in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Edit Databricks notebooks: create and run cells, use keyboard shortcuts and the toolbar, edit side by side, and generate code inline with Genie Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can perform various actions on a cell. The cell run menu lets you select whether to run a cell, all cells above it, or all cells below it. There are cell icons that allow you to quickly change the coding language, delete a cell, and access Genie Code. The cell actions menu lets you cut and copy cells, move cells around in the notebook, and hide code or results within a cell.

### Run a cell

To run a code cell, click the right arrow at upper-left of the cell. To access the cell run menu, click the down arrow next to it and select the context to run the cell.

![Cell run menu.](<../../_media/cell_run_new_0ecdee_38a70c.png>)

After a cell has been run, a notice appears to the right of the cell run menu, showing the last time the cell was run and its duration. Hover your cursor over the notice for more details.

To show detailed run information by default, click your profile image at the top right. Then click **Settings** > **Developer** > **Show detailed command run information**.

![last run image](<../../_media/last_cell_run_cc2d6c_5a2645.png>)

If you have a tabular result output, you can also access this information by hovering over the "Last refreshed" text in the table's bottom right corner.

#### Run selected cells

You can run a single cell or a collection of cells. To select a single cell, click anywhere inside the cell. To select multiple cells, hold down the `Command` key on MacOS or the `Ctrl` key on Windows, and click the cell outside of the text area as shown in the screenshot.

![how to select multiple cells](<../../_media/select_multiple_cells_260b36_a83ae9.png>)

To run the selected cells, click **Run** > **Run and debug** > **Run selected cell(s)** or use the keyboard shortcut `Command + Enter` on MacOS or `Ctrl + Enter` on Windows.
The behavior of this command depends on the compute resource that the notebook is attached to.

- On a compute resource running Databricks Runtime 13.3 LTS or below, selected cells are executed individually. If an error occurs in a cell, the execution continues with subsequent cells.
- On a compute resource running Databricks Runtime 14.0 or above, or on a SQL warehouse, selected cells are executed as a batch. Any error halts execution, and you can't cancel the execution of individual cells. You can use the **Interrupt** button to stop execution of all cells.

#### Run selected text

You can highlight code or SQL statements in a notebook cell and run only the highlighted code. This is useful when you want to quickly iterate on code and queries.

1. Highlight the lines you want to run.
2. Select **Run > Run selected text** or use the keyboard shortcut `Ctrl`+`Shift`+`Enter`. If no text is highlighted, **Run Selected Text** executes the current line.

   ![run selected lines](<../../_media/run_selected_text_3d20f1_4f2bc7.gif>)

If you are using [mixed languages in a cell](<../notebooks_code/_index.md>), you must include the `%<language>` line in the selection.

**Run selected text** also executes collapsed code, if there is any in the highlighted selection.

Special cell commands such as `%run`, `%pip`, and `%sh` are supported.

You can't use **Run selected text** on cells that have multiple output tabs (that is, cells where you have defined a data profile or visualization).

### Cell icons

The following screenshot describes the icons that appear at the upper-right of a notebook cell:

![upper-right cell icons](<../../_media/notebook_cell_icons_dba026_9d8031.png>)

**Language selector:** Select the language for the cell.

**Genie Code:** Toggle open or close Genie Code inline in the code cell. You can enter a prompt for Genie Code to help you generate code.

**Cell focus:** Enlarge the cell to make editing easier.

**Display cell actions menu:** Open the cell actions menu. The options in this menu are slightly different for code and Markdown cells.

**Delete cell:** Delete the cell.

![Cell actions menu](<../../_media/new_cell_actions_2e0d9a_47f995.png>)

### Delete a cell

To delete a cell, click the trash icon to the right of the cell. This icon only appears when you hover your cursor over the cell.

![cell trash icon](<../../_media/trash_icon_289842_6964c3.png>)

### Move a cell

To move a cell up or down, click and hold the drag handle icon ![Drag icon.](<../../_media/dragicon_e9ba95_fd19dd.svg>) to the left of the cell.



You can also select **Move up** or **Move down** from the cell actions menu.

### Cut, copy, and paste cells

There are several options for cutting and copying cells. However, if you are using the Safari browser, only the keyboard shortcuts are available.

- From the cell actions menu select **Cut cell** or **Copy cell**.
- Use keyboard shortcuts: `Command-X` or `Ctrl-X` to cut and `Command-C` or `Ctrl-C` to copy.
- Use the **Edit** menu at the top of the notebook. Select **Cut** or **Copy**.

After you cut or copy cells, you can paste those cells elsewhere in the notebook, into a different notebook, or a notebook in a different browser tab or window. To paste cells, use the keyboard shortcut `Command-V` or `Ctrl-V`. The cells are pasted below the current cell.

To undo cut or paste actions, you can use the keyboard shortcut `Command-Z` or `Ctrl-Z` or the menu options **Edit > Undo cut cells** or **Edit > Undo paste cells**.

To select adjacent cells, click in a Markdown cell and then use **Shift** + **Up** or **Down** to select the cells above or below it. Use the edit menu to copy, cut, paste, or delete the selected cells as a group. To select all cells, select **Edit > Select all cells** or use the command mode shortcut **Cmd+A**.

### Add code comments

To discuss code with collaborators, highlight code in a cell and add a comment. You can also mention teammates or Genie Code in a comment. See [Code comments](<../notebooks_collaborate.md#command-comments>).

![comment icon](<../../_media/cell_comment_icon_113e56_8ab1dd.png>)

### Add a cell to a dashboard

To add a Markdown cell or a cell that has tabular results to a dashboard, select **Add to dashboard** from the cell actions menu. For more information, see [Dashboards in Databricks notebooks](<../dashboards.md>).

### Link to a cell

To get a URL link to a specific command in your notebook, click ![Fullscreen icon.](<../../_media/fullscreenicon_d42f9c_f4b4f5.svg>) to open focus mode and copy the URL from the browser address bar. To exit focus mode, click ![Fullscreen exit icon.](<../../_media/fullscreenexiticon_d3ab9d_af84ee.svg>).

### Open Genie Code

You can open Genie Code in two ways:

- **In an existing cell**: click the Genie Code icon ![Sparkle genie code icon.](<../../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) in the upper-right corner of the cell.
- **In a new cell**: hover over a cell at the top or bottom and click **+ Genie Code**. See [Create cells](#add-a-cell) for details.

Use Genie Code in a code cell to get help or suggestions for your code. Genie Code must be enabled in your workspace.
