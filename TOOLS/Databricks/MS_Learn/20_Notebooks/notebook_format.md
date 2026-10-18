---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_format"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-format"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks notebook format

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-format)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks notebooks are created in IPYNB format by default. You can change the default format to source format on the Developer Settings page.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-format](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, notebooks in Databricks are created in `.ipynb` (IPython or Jupyter) format. You can also choose to use source format instead.

You can still import and export notebooks in various formats. See [Import and export Databricks notebooks](<notebook_export_import.md>).

## Notebook formats

Databricks supports creating and editing notebooks in two formats: IPYNB (default) and source.

You can manage source files, including notebooks, using [Git folders](<../23_Developers/repos.md>). Only certain [Databricks asset types](<../23_Developers/supported_artifact_types.md>) are supported in Git folders. The format affects how notebooks are committed to remote repositories, as described in the table below.

| Notebook source format | Description |
| --- | --- |
| source | A basic format that only captures source code, with a suffix that signals the code language, such as `.py`, `.scala`, `.r` and `.sql`. |
| IPYNB (Jupyter) | A rich format that captures source code, notebook environment, visualization definitions, notebook widgets, and optional outputs. An IPYNB notebook can contain code in any language supported by Databricks notebooks (despite the `py` part of `.ipynb`). Using the IPYNB format, you can optionally version control the output of a notebook along with the notebook. |

The IPYNB format also supports a better viewing experience for Databricks notebooks on remote Git repositories. If you use GitHub or GitLab, you can enable features that give you enhanced diffs of your notebooks in pull requests, making it easier to view and code review changes to a notebook.

To learn more about GitHub support for rich diffs of IPYNB notebooks, see [Feature Preview: Rich Jupyter Notebook Diffs](https://github.blog/changelog/2023-03-01-feature-preview-rich-jupyter-notebook-diffs/). To learn more about GitLab support for IPYNB notebook diffs, see [Jupyter Notebook files](https://docs.gitlab.com/ee/user/project/repository/files/jupyter_notebooks/index.html).

To distinguish source format notebooks from regular Python, Scala, and SQL files, Azure Databricks adds the comment “`Databricks notebook source`” to the top of Python, Scala, and SQL notebooks. This comment ensures that Azure Databricks correctly parses the file as a notebook rather than a script file.

## Change the default notebook format setting

IPYNB notebooks are the default format when creating a new notebook on Azure Databricks.

To change the default to the Azure Databricks source format, log into your Azure Databricks workspace, click your profile in the upper-right of the page, then click **Settings** and navigate to **Developer**. Change the notebook format default under the **Editor settings** heading.

![Change the default notebook format in developer settings of your profile](<../_media/change_notebook_format_006029_5fe752.png>)

## Convert notebook format

You can convert an existing notebook to another format through the Azure Databricks UI.

To convert an existing notebook to another format:

1. Open the notebook in your workspace.
2. Select **File** from the workspace menu, select **Notebook format**, and choose the format you want. You can choose either **Jupyter (.ipynb) (Recommended)** or **Source (.scala, .py, .sql, .r)**. The notebook's current format is greyed out and has a checkmark next to it.

   ![The workspace file menu, expanded, showing the notebook format option.](<../_media/notebook_format_c3fa13_6fa6cc.png>)

For more information on the kinds of notebooks supported in Azure Databricks, see [Import and export Databricks notebooks](<notebook_export_import.md>).

## Manage IPYNB notebook output commits

Outputs are the results of running a notebook on the Databricks platform, including table displays and visualizations. For IPYNB notebooks in source-controlled folders, you can manage how notebook outputs are committed to the remote repository.

### Allow committing `.ipynb` notebook output

Outputs can be committed only if a workspace administrator has enabled this feature. By default, the administrative setting for Git folders doesn't allow `.ipynb` notebook output to be committed. If you have administrator privileges for the workspace, you can change this setting:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Under **Workspace admin**, click **Development**.
3. In the **Repos** section, set **Allow repos to export IPYNB output** to **Allow: IPYNB outputs can be toggled on**.

   ![Admin console: Allow Git folders to Export IPYNB outputs.](<../_media/allow_commit_ipynb_ef9432_64d86f.png>)

Important

When outputs are included, the visualization and dashboard configurations are included in the `.ipynb` notebooks you create.

### Control IPYNB notebook output artifact commits

The `.databricks/commit_outputs` configuration file in your repository controls which `.ipynb` notebook outputs are committed. After a workspace admin allows output commits, you can create this file from the Git dialog:

1. Open the [Git dialog](<../23_Developers/git_operations_with_repos/_index.md>) for a Git folder that contains a `.ipynb` notebook but no `.databricks/commit_outputs` file.
2. In the info alert at the top of the dialog, click **Create commit\_outputs config file**.

   ![Notebook commit UI: Create commit_outputs file button.](<../_media/commit_message_output_option_0d9017_7b0b4b.png>)

You can also use the **File** menu to include or exclude outputs for a specific IPYNB notebook. If the configuration file doesn't exist, Azure Databricks creates it when you make your selection. Use this option if you dismissed the alert in the Git dialog.

1. In the **File** menu, select **Commit notebook outputs**. The menu item is available only for IPYNB notebooks in a Git folder, after a workspace admin allows output commits.

   ![Notebook editor: Commit notebooks outputs status and control.](<../_media/commit_nb_outputs_746aca_65d343.png>)
2. In the **Commit outputs configuration** dialog, select **Include Outputs** or **Exclude Outputs**, and then click **Change**.

   ![Commit notebooks outputs dialog box.](<../_media/commit_nb_outputs_db_1c1c22_f392ec.png>)
