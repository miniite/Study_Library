---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/basic_editing/02_Notebook_toolbar_icons_and_buttons"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic editing in Databricks notebooks - Notebook toolbar icons and buttons

[← Create a notebook](<01_Create_a_notebook.md>) · [Right sidebar actions →](<03_Right_sidebar_actions.md>) · section 2/5 of [Basic editing in Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Edit Databricks notebooks: create and run cells, use keyboard shortcuts and the toolbar, edit side by side, and generate code inline with Genie Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing](https://learn.microsoft.com/en-us/azure/databricks/notebooks/basic-editing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The toolbar includes menus and icons that you can use to manage and edit the notebook.

![Notebook toolbar](<../../_media/toolbar_40a077_8e806a.png>)

Next to the notebook name are buttons to [change the default language of the notebook](<../notebooks_code/_index.md>) and, if the notebook is included in a Databricks Git folder, [open the Git dialog](<../../23_Developers/git_operations_with_repos/_index.md>).

To view [previous versions](<../notebook_version_history.md>) of the notebook, click the “Last edit…” message to the right of the menus.

The icons and buttons at the right of the toolbar are described in the following table:

| Icon | Description |
| --- | --- |
| Run all button Interrupt execution button | [Run all cells or stop execution](<../run_notebook.md>). The name of this button changes depending on the state of the notebook. |
| Notebook header compute selector | Open [compute selector](<../notebook_compute.md#attach>). When the notebook is connected to a cluster or SQL warehouse, this button shows the name of the compute resource. |
| Notebook header job scheduler | Open [job scheduler](<../schedule_notebook_jobs.md>). |
| Notebook header LFPs selector | Open [Lakeflow pipelines](<../../07_Data_Engineering/notebook_devex.md>). This button appears only if the notebook is part of a pipeline. |
| Notebook header share button | Open [permissions dialog](<../notebooks_collaborate.md>). |
