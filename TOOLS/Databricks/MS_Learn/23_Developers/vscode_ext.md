---
id: "TOOLS/Databricks/MS_Learn/23_Developers/vscode_ext"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks IDE extension

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the Databricks extension for Visual Studio Code, which enables you to connect your local development machine to a remote Databricks workspace with just a few clicks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks IDE extension enables you to connect to your remote Azure Databricks workspaces from [Visual Studio Code](https://code.visualstudio.com) or [Cursor](https://cursor.com/) on your local development machine. You can then:

- Define, deploy, and run Declarative Automation Bundles to apply CI/CD patterns and best practices to your Lakeflow Jobs, Lakeflow pipelines, and MLOps Stacks using the Visual Studio Code UI. See [What are Declarative Automation Bundles?](<bundles_ac2b9f.md>) and [Bundle and explorer features](<bundles.md>).
- Run local Python code files from Visual Studio Code on Azure Databricks clusters or serverless compute in your remote workspaces. See [Run a Python file on a cluster](<run.md#file-cluster>).
- Run local Python code files (`.py`) and Python, R, Scala, and SQL notebooks (`.py`, `.ipynb`, `.r`, `.scala`, and `.sql`) from Visual Studio Code as Lakeflow Jobs in your remote workspaces. See [Run a Python file as a job](<run.md#file-job>).
- Set up and configure your debugging environment and Databricks Connect using a simple checklist that triggers selection dialogs. See [Debug code using Databricks Connect for the Databricks IDE extension](<databricks_connect.md>).
- Debug notebooks cell by cell within Visual Studio Code with Databricks Connect. See [Run and debug notebook cells with Databricks Connect using the Databricks IDE extension](<notebooks.md>).
- Synchronize local code that you develop in Visual Studio Code with code in your remote workspaces. See [Sync your workspace folder with Databricks](<configure/_index.md>)

Note

The Databricks IDE extension supports running R, Scala, and SQL notebooks as automated jobs but does not provide any deeper support for these languages within Visual Studio Code.

## Get started

To get started using the Databricks IDE extension:

- [Install](<install.md>) the extension.
- [Create](#create-project) a new Databricks project or [convert](#convert-project) an existing Visual Studio Code project.
- [Configure](<configure/_index.md>) your project easily using the Databricks extension UI.
- Run some Python code as part of the [extension tutorial](<tutorial.md>).
- Debug your code using the [Databricks Connect integration](<databricks_connect.md>).
- Test your code using `pytest`. See [Run Python tests using the Databricks IDE extension](<pytest.md>).

## Create a new Databricks project

Once the extension is installed, you can create a new Databricks project using the Databricks IDE extension:

1. Launch Visual Studio Code.
2. Click the **Databricks** icon in the Visual Studio Code sidebar to open the extension.
3. Click **Create a new project**.
4. In the **Command Palette**, select a host and authentication method for the project. See [Set up authorization for the Databricks IDE extension](<authentication.md>).
5. In **Provide a path to a folder where you would want your new project to be**, enter the path to a folder on your local development computer where you want to create the project, or click **Open folder selection dialog** and select the path to the project folder.
6. For **Template to use** in the Databricks project initialization view, use the up and down arrows to select a project template, and then press **Enter**. For information about bundle project templates, see [Declarative Automation Bundles project templates](<templates/_index.md>).
7. Type a **Unique name for this project** for the project or leave the default project name of `my_project`, then pressing **Enter**.
8. Choose whether to add a stub (sample) notebook, a stub (sample) Delta Live Tables pipeline, or a stub (sample) Python package to the project, or any combination of these stubs (samples).
9. Press any key to close the **Databricks Project Init** editor tab.
10. For **Select the project you want to open**, choose the project you just created.

## Open an existing Declarative Automation Bundles project

A Declarative Automation Bundles project has a `databricks.yml` file in the project's root folder. See [Declarative Automation Bundles configuration](<settings_e2ab5f/_index.md>). If you want to use the extension with an existing Declarative Automation Bundles project:

1. Launch Visual Studio Code. From the main menu, click **File** > **Open Folder** and navigate to the directory that contains your bundle project.
2. Click the **Databricks** icon in the Visual Studio Code sidebar to open and begin using features of the extension.

   If the Databricks IDE extension discovers more than one Declarative Automation Bundles project in the current folder, it lets you choose to open a project or create a project configuration file in the root folder.

   ![Open existing Databricks project](<../_media/project_creation_6ccb16_4aa821.png>)

   - If you chose a project, in the **Command Palette**, select your existing Declarative Automation Bundles project.
   - If you create a configuration in the root folder, that folder becomes a bundle project.
3. Select a host and authentication method for the project. See [Set up authorization for the Databricks IDE extension](<authentication.md>).

Note

If you open a project created using the Databricks IDE extension v1, migration is attempted automatically using the project's existing authentication and workspace configuration. The migration button is only available if the automatic migration fails.

### Switch between Databricks projects

The Databricks IDE extension allows you to have multiple Databricks projects within your Visual Studio Code workspace and easily switch between them. With your multi-bundle project open in the Visual Studio Code workspace:

1. Click the **Databricks** icon in the Visual Studio Code sidebar to open the extension.
2. Click **Local Folder** to select the project for the extension to use.

   ![Local Folder selector](<../_media/active_workspace_folder_a81c5b_021fe2.png>)

Note

Run actions are only available for files in the active bundle.

## Convert a project to a Databricks project

If you have an existing project that you want to convert to a Databricks project:

1. Launch Visual Studio Code. From the main menu, click **File** > **Open Folder** and navigate to your project to open it.
2. Click the **Databricks** icon in the Visual Studio Code sidebar to open the extension.
3. Click **Create configuration**.
4. In the **Command Palette**, select a host and authentication method for the project. See [Set up authorization for the Databricks IDE extension](<authentication.md>).
