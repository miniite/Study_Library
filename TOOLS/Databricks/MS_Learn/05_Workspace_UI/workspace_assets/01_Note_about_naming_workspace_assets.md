---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/workspace_assets/01_Note_about_naming_workspace_assets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-assets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to workspace objects - Note about naming workspace assets

[← overview](<_index.md>) · [Share a file, folder, or notebook URL →](<02_Share_a_file_folder_or_notebook_UR.md>) · section 1/2 of [Introduction to workspace objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Get a high-level overview of the objects you can operate on in an Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-assets](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-assets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A workspace asset's full name consists of its **base name** and its **file extension**. For example, a notebook's file extension can be `.py`, `.sql`, `.scala`, `.r`, and `.ipynb` depending on the notebook's language and format.

When you create a notebook asset, its base name and its full name (the base name concatenated with the file extension) must be unique within any workspace folder. When you name an asset, Databricks checks to see if it meets this criteria by adding the file extension to it. If the full name matches an existing file in the folder, that name is not allowed and you must choose a new notebook name. For example, if you try to create a Python notebook (in Python source format) named `test` in the same folder as a Python file named `test.py`, it won't be allowed.

If a folder already contains assets with duplicate names, file-based access to that folder can fail. To resolve this, see [Resolve duplicate asset names](<../../06_Data_guides/workspace_interact.md#resolve-duplicate-asset-names>).

## Clusters

Azure Databricks clusters provide a unified platform for various use cases such as running production ETL pipelines, streaming analytics, ad-hoc analytics, and machine learning. A cluster is a type of Azure Databricks *compute resource*. Other compute resource types include Azure Databricks [SQL warehouses](<../../18_Compute/sql_warehouse.md>).

For detailed information on managing and using clusters, see [Compute](<../../18_Compute/compute.md>).

## Notebooks

A notebook is a web-based interface to documents containing a series of runnable cells (commands) that operate on files and [tables](<../../21_Tables/tables.md>), [visualizations](<../../06_Data_guides/visualizations.md>), and narrative text. Commands can be run in sequence, referring to the output of one or more previously run commands.

Notebooks are one mechanism for running code in Azure Databricks. The other mechanism is [jobs](<../../07_Data_Engineering/jobs.md>).

For detailed information on managing and using notebooks, see [Databricks notebooks](<../../20_Notebooks/notebooks.md>).

## Jobs

Jobs are one mechanism for running code in Azure Databricks. The other mechanism is notebooks.

For detailed information on managing and using jobs, see [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>).

## Libraries

A library makes third-party or locally-built code available to notebooks and jobs running on your clusters.

For detailed information on managing and using libraries, see [Install libraries](<../../18_Compute/libraries/_index.md>).

## Data

You can import data into a distributed file system mounted into an Azure Databricks workspace and work with it in Azure Databricks notebooks and clusters. You can also use a wide variety of Apache Spark data sources to access data.

For detailed information on loading data, see [Ingest with SQL and Spark APIs](https://learn.microsoft.com/en-us/azure/databricks/ingestion/).

## Files

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

In Databricks Runtime 11.3 LTS and above, you can create and use arbitrary files in the Databricks workspace. Files can be any file type. Common file type examples include:

- `.py` files used in custom modules.
- `.md` files, such as `README.md`.
- `.csv` or other small data files.
- `.txt` files.
- Log files.

For detailed information on using files, see [Work with files on Azure Databricks](<../../06_Data_guides/files_9adc0c/_index.md>). For information about how to use files to modularize your code as you develop with Databricks notebooks, see [Share code between Databricks notebooks](<../../20_Notebooks/share_code.md>)

## Git folders

Git folders are Azure Databricks folders whose contents are co-versioned together by syncing them to a remote Git repository. Using Databricks Git folders, you can develop notebooks in Azure Databricks and use a remote Git repository for collaboration and version control.

For detailed information on using repos, see [Azure Databricks Git folders](<../../23_Developers/repos.md>).

## Models

*Model* refers to a model registered in MLflow Model Registry. Model Registry is a centralized model store that enables you to manage the full lifecycle of MLflow models. It provides chronological model lineage, model versioning, stage transitions, and model and model version annotations and descriptions.

For detailed information on managing and using models, see [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).

## Experiments

An MLflow experiment is the primary unit of organization and access control for MLflow runs, including agent traces, LLM application evaluations, and ML model training runs. All MLflow runs belong to an experiment. Each experiment lets you visualize, search, and compare runs, and download and run artifacts or metadata for analysis in other tools.

For detailed information on managing and using experiments, see [Organize training runs with MLflow experiments](<../../15_Machine_learning/experiments/_index.md>).

## Queries

Queries are SQL statements that allow you to interact with your data. For more information, see [Access and manage saved queries](<../../09_Data_warehousing/queries.md>).

## Dashboards

Dashboards are presentations of query visualizations and commentary. See [Dashboards](<../../16_Business_intelligence/dashboards.md>).

## Alerts

Alerts are notifications that a field returned by a query has reached a threshold. For more information, see [Databricks SQL alerts](<../../09_Data_warehousing/alerts.md>).

## References to workspace objects

Historically, users were required to include the `/Workspace` path prefix for some Databricks APIs (`%sh`) but not for others (`%run`, REST API inputs).

Users can use workspace paths with the `/Workspace` prefix everywhere. Old references to paths without the `/Workspace` prefix are redirected and continue to work. We recommend that all workspace paths carry the `/Workspace` prefix to differentiate them from Volume and DBFS paths.

The prerequisite for consistent `/Workspace` path prefix behavior is this: There cannot be a `/Workspace` folder at the workspace root level. If you have a `/Workspace` folder on the root level and want to enable this UX improvement, delete or rename the `/Workspace` folder you created and contact your Azure Databricks account team.
