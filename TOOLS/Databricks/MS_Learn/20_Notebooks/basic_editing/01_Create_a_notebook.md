---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/basic_editing/01_Create_a_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic editing in Databricks notebooks - Create a notebook

[← overview](<_index.md>) · [Notebook toolbar icons and buttons →](<02_Notebook_toolbar_icons_and_buttons.md>) · section 1/5 of [Basic editing in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Edit Databricks notebooks: create and run cells, use keyboard shortcuts and the toolbar, edit side by side, and generate code inline with Genie Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a new notebook in several ways:

- [Use the New button in the sidebar](<../notebooks_manage.md#use-the-create-button>)
- [Create a notebook in any folder](<../notebooks_manage.md#create-a-notebook-in-any-folder>)
- [Create a notebook in a new tab](<../notebooks_manage.md#create-notebook-tab>)

When you create a new notebook, it is saved to a `Drafts` folder in your home workspace. After you name the notebook, it moves out of the `Drafts` folder into your home workspace folder.

## Open a notebook

To open a notebook, use the workspace [Search function](<../../05_Workspace_UI/search/_index.md>) or use the workspace browser to [navigate to the notebook](<../../05_Workspace_UI/workspace_browser.md>) and click the notebook's name or icon.

If you have [tabs for notebooks and files enabled](<../notebooks_manage.md#enable-tabs>), you can [open a notebook in a new tab](<../notebooks_manage.md#open-notebook>).

## Edit notebooks side by side

To view and edit notebooks side by side, click ![Column split icon.](<../../_media/columnspliticon_382f87_fb21c1.svg>) to add a split view of the current notebook. You can also drag a notebook tab and drop it to the right to edit notebooks side by side.

.

## Notebook cells

Notebooks contain a collection of two types of cells: code cells and Markdown cells. Code cells contain runnable code. Markdown cells contain Markdown code that renders as text and graphics. Use Markdown to document or illustrate your code. You can add or remove cells of either type to your notebook to structure your work. A notebook can contain up to 10,000 cells.

You can run a single cell, a group of cells, or the whole notebook. A notebook cell can contain at most 6 MB, and its output is limited to 20 MB.
