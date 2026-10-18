---
id: "TOOLS/Databricks/MS_Learn/23_Developers/run"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/run"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a file on a cluster or a file or notebook as a job in Azure Databricks using the Databricks IDE extension

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/run)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to run a file on a cluster or a file or notebook as a job in Azure Databricks using the Databricks extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/run](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/run); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks IDE extension allows you to run your Python code on a cluster or your Python, R, Scala, or SQL code or notebook as a job in Azure Databricks.

This information assumes that you have already installed and set up the Databricks IDE extension. See [Install the Databricks IDE extension](<install.md>).

Note

To debug code or notebooks from within Visual Studio Code, use Databricks Connect. See [Debug code using Databricks Connect for the Databricks IDE extension](<databricks_connect.md>) and [Run and debug notebook cells with Databricks Connect using the Databricks IDE extension](<notebooks.md>).

## Run a Python file on a cluster

Note

This feature is not available when using serverless compute.

To run a Python file on an Azure Databricks cluster using the Databricks IDE extension, with the extension and your project opened:

1. Open the Python file that you want to run on the cluster.
2. Do one of the following:
   - In the file editor's title bar, click the **Run on Databricks** icon, and then click **Upload and Run File**.

     ![Upload and run file from from icon](<../_media/upload_and_run_file_icon_64f4b1_c1a857.png>)
   - In **Explorer** view (**View > Explorer**), right-click the file, and then select **Run on Databricks** > **Upload and Run File** from the context menu.

     ![Upload and run file from context menu](<../_media/upload_and_run_file_context_c07fc5_b6978d.png>)

The file runs on the cluster, and output is available in the **Debug Console** (**View > Debug Console**).

## Run a Python file as a job

To run a Python file as an Azure Databricks job using the Databricks IDE extension, with the extension and your project opened:

1. Open the Python file that you want to run as a job.
2. Do one of the following:
   - In the file editor's title bar, click the **Run on Databricks** icon, and then click **Run File as Workflow**.

     ![Run file as workflow from icon](<../_media/run_file_as_workflow_icon_4396fc_a4e0c5.png>)
   - In **Explorer** view (**View > Explorer**), right-click the file, and then select **Run on Databricks** > **Run File as Workflow** from the context menu.

     ![Run file as workflow from context menu](<../_media/run_file_as_workflow_context_93863c_84e61d.png>)

A new editor tab appears, titled **Databricks Job Run**. The file runs as a job in the workspace, and any output is printed to the new editor tab's **Output** area.

To view information about the job run, click the **Task run ID** link in the new **Databricks Job Run** editor tab. Your workspace opens and the job run's details are displayed in the workspace.

## Run a Python, R, Scala, or SQL notebook as a job

To run a notebook as an Azure Databricks job using the Databricks IDE extension, with the extension and your project opened:

1. Open the notebook that you want to run as a job.

   Tip

   To turn a Python, R, Scala, or SQL file into an Azure Databricks notebook, add the comment `# Databricks notebook source` to the beginning of the file, and add the comment `# COMMAND ----------` before each cell. For more information, see [Convert a file to a notebook](<../20_Notebooks/notebook_export_import.md#convert>).

   ![A Python code file formatted as a Databricks notebook1](<../_media/notebook_code_0ee922_a296ab.png>)
2. Do one of the following:

   - In the notebook file editor's title bar, click the **Run on Databricks** icon, and then click **Run File as Workflow**.

     Note

     If **Run on Databricks as Workflow** is not available, see [Create a custom run configuration](#custom-run).
   - In **Explorer** view (**View > Explorer**), right-click the notebook file, and then select **Run on Databricks** > **Run File as Workflow** from the context menu.

A new editor tab appears, titled **Databricks Job Run**. The notebook runs as a job in the workspace. The notebook and its output are displayed in the new editor tab's **Output** area.

To view information about the job run, click the **Task run ID** link in the **Databricks Job Run** editor tab. Your workspace opens and the job run's details are displayed in the workspace.

## Create a custom run configuration

A custom run configuration for the Databricks IDE extension allows you to pass custom arguments to a job or a notebook, or create different run settings for different files. For more information, see [Launch configurations](https://code.visualstudio.com/docs/debugtest/debugging-configuration) in the Visual Studio Code documentation.

To create a custom run configuration, click **Run > Add Configuration** from the main menu in Visual Studio Code. Then select either **Databricks** for a cluster-based run configuration or **Databricks: Workflow** for a job-based run configuration.

For example, the following custom run configuration modifies the **Run File as Workflow** launch command to pass the `--prod` argument to the job:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "databricks-workflow",
      "request": "launch",
      "name": "Run on Databricks as Workflow",
      "program": "${file}",
      "parameters": {},
      "args": ["--prod"]
    }
  ]
}
```

Tip

Add `"databricks": true` to your `"type": "python"` configuration if you want to use Python configuration and take advantage of the Databricks Connect authentication that is part of the extension setup.
