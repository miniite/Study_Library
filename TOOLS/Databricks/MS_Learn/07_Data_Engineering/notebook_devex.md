---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/notebook_devex"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/notebook-devex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop and debug pipelines with a notebook (legacy)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/notebook-devex)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the legacy notebook editing experience in Lakeflow pipelines to develop and debug ETL pipelines (deprecated; use the Lakeflow Pipelines Editor instead).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/notebook-devex](https://learn.microsoft.com/en-us/azure/databricks/ldp/notebook-devex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can develop and debug ETL pipelines from a Azure Databricks notebook connected to a pipeline using the legacy notebook editing experience.

Important

This page describes the legacy notebook editing experience. This feature can no longer be enabled and is only accessible in workspaces that previously opted out of the Lakeflow Pipelines Editor. The notebook editing experience is deprecated and will be removed.

The default experience is the Lakeflow Pipelines Editor. Use the Lakeflow Pipelines Editor to edit notebooks, or Python or SQL code files for a pipeline. For more information, see [Develop and debug ETL pipelines with the Lakeflow Pipelines Editor](<multi_file_editor/_index.md>).

## Overview of notebooks in pipelines

When you work on a Python or SQL notebook that is configured as source code for an existing pipeline, you can connect the notebook directly to the pipeline. When the notebook is connected to the pipeline, the following features are available:

- Start and validate the pipeline from the notebook.
- View the pipeline's dataflow graph and event log for the latest update in the notebook.
- View pipeline diagnostics in the notebook editor.
- View the status of the pipeline's cluster in the notebook.
- Access the pipeline UI from the notebook.

## Prerequisites

- You must have an existing pipeline with a Python or SQL notebook configured as source code.
- You must either be the owner of the pipeline or have the `CAN_MANAGE` privilege.

## Limitations

- The features covered in this article are only available in Azure Databricks notebooks. Workspace files are not supported.
- The web terminal is not available when attached to a pipeline. As a result, it is not visible as a tab in the bottom panel.

## Connect a notebook to a pipeline

Inside the notebook, click on the drop-down menu used to select compute. The drop-down menu shows all your pipelines with this notebook as source code. To connect the notebook to a pipeline, select it from the list.

## View the pipeline's cluster status

To easily understand the state of your pipeline's cluster, its status is shown in the compute drop-down menu with a green color to indicate that the cluster is running.

## Validate pipeline code

You can [validate the pipeline](<updates/_index.md>) to check for syntax errors in your source code without processing any data.

To validate a pipeline, do one of the following:

- In the top-right corner of the notebook, click **Validate**.
- Press `Shift+Enter` in any notebook cell.
- In a cell's dropdown menu, click **Validate Pipeline**.

Note

If you attempt to validate your pipeline while an existing update is already running, a dialog box displays asking if you want to terminate the existing update. If you click **Yes**, the existing update stops, and a *validate* update automatically starts.

## Start a pipeline update

To start an update of your pipeline, click the **Start** button in the top-right corner of the notebook. See [Run a pipeline update](<updates/_index.md>).

## View the status of an update

The top panel in the notebook displays whether a pipeline update is:

- Starting
- Validating
- Stopping

## View errors and diagnostics

After you start a pipeline update or validation, any errors are shown inline with a red underline. Hover over an error to see more information.

## View pipeline events

When attached to a pipeline, there is a pipeline event log tab at the bottom of the notebook.

![Event log](<../_media/dlt_event_log_tab_a86651_3117e8.png>)

## View the pipeline Dataflow Graph

To view a pipeline's dataflow graph, use the pipeline graph tab at the bottom of the notebook. Selecting a node in the graph displays its schema in the right panel.

![Dataflow Graph](<../_media/dataflow_graph_26615c_6e3d9a.png>)

## How to access the pipeline UI from the notebook

To easily jump to the pipeline UI, use the menu in the top-right corner of the notebook.

![Open in pipeline UI from notebook](<../_media/open_in_dlt_ui_f0464e_1a1dc5.png>)

## Access driver logs and the Spark UI from the notebook

The driver logs and Spark UI associated with the pipeline being developed can be easily accessed from the notebook's **View** menu.

![Access driver logs and Spark UI](<../_media/driver_logs_spark_ui_9a835c_6f098a.png>)
