---
id: "TOOLS/Databricks/MS_Learn/23_Developers/r/01_Tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for R - Tutorial

[← overview](<_index.md>) · [Step 3: Add the Databricks Connect package and other dependencies →](<02_Step_3_Add_the_Databricks_Connect.md>) · section 1/3 of [Databricks Connect for R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Databricks Connect for R. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the following tutorial you create a project in RStudio, install and configure Databricks Connect for Databricks Runtime 13.3 LTS and above, and run simple code on compute in your Databricks workspace from RStudio. For supplemental information about this tutorial, see the “Databricks Connect” section of [Spark Connect, and Databricks Connect v2](https://spark.rstudio.com/deployment/databricks-spark-connect) on the `sparklyr` website.

This tutorial uses RStudio Desktop and Python 3.10. If you don't have them already installed, [install R and RStudio Desktop](https://posit.co/download/rstudio-desktop/) and Python 3.10.

## Requirements

To complete this tutorial, you must meet the following requirements:

- Your target Azure Databricks workspace and cluster must meet the requirements for [Compute configuration for Databricks Connect](<../cluster_config/_index.md>).
- You must have your cluster ID available. To get your cluster ID, in your workspace, click **Compute** on the sidebar, and then click your cluster's name. In your web browser's address bar, copy the string of characters between `clusters` and `configuration` in the URL.

## Step 1: Create a personal access token

Note

Databricks Connect for R authentication currently only supports Azure Databricks personal access tokens.

This tutorial uses Azure Databricks [personal access token authentication](<../pat/_index.md>) for authenticating with your Azure Databricks workspace.

If you already have an Azure Databricks personal access token, skip to Step 2. If you are not sure whether you already have an Azure Databricks personal access token, you can follow this step without affecting any other Azure Databricks personal access tokens in your user account.

To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../pat/_index.md>).

## Step 2: Create the project

1. Start RStudio Desktop.
2. On the main menu, click **File > New Project**.
3. Select **New Directory**.
4. Select **New Project**.
5. For **Directory name** and **Create project as subdirectory of**, enter the new project directory's name and where to create this new project directory.
6. Select **Use renv with this project**. If prompted to install an updated version of the `renv` package, click **Yes**.
7. Click **Create Project**.

![Create the RStudio Desktop project](<../../_media/create_project_rstudio_1af2c2_1c8e16.png>)
