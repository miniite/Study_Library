---
id: "TOOLS/Databricks/MS_Learn/23_Developers/r/02_Step_3_Add_the_Databricks_Connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for R - Step 3: Add the Databricks Connect package and other dependencies

[← Tutorial](<01_Tutorial.md>) · [Step 4: Set environment variables for the workspace URL, access token, and cluster ID →](<03_Step_4_Set_environment_variables_f.md>) · section 2/3 of [Databricks Connect for R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use Databricks Connect for R. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the RStudio Desktop main menu, click **Tools > Install Packages**.
2. Leave **Install from** set to **Repository (CRAN)**.
3. For **Packages**, enter the following list of packages that are prerequisites for the Databricks Connect package and this tutorial:

   ```
   sparklyr,pysparklyr,reticulate,usethis,dplyr,dbplyr
   ```
4. Leave **Install to Library** set to your R virtual environment.
5. Make sure that **Install dependencies** is selected.
6. Click **Install**.

![Install the Databricks Connect package dependencies](<../../_media/add_pkg_deps_rstudio_e8081b_f495e2.png>)

1. When you are prompted in the **Console** view (**View > Move Focus to Console**) to proceed with the installation, enter `Y`. The `sparklyr` and `pysparklyr` packages and their dependencies are installed in your R virtual environment.
2. In the **Console** pane, use `reticulate` to install Python by running the following command. (Databricks Connect for R requires `reticulate` and Python to be installed first.) In the following command, replace `3.10` with the major and minor version of the Python version that is installed on your Azure Databricks cluster. To find this major and minor version, see the “System environment” section of the release notes for your cluster's Databricks Runtime version in [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

   ```
   reticulate::install_python(version = "3.10")
   ```
3. In the **Console** pane, install the Databricks Connect package by running the following command. In the following command, replace `13.3` with the Databricks Runtime version that is installed on your Azure Databricks cluster. To find this version, on your cluster's details page in your Azure Databricks workspace, on the **Configuration** tab, see the **Databricks Runtime Version** box.

   ```
   pysparklyr::install_databricks(version = "13.3")
   ```

   If you do not know the Databricks Runtime version for your cluster or you do not want to look it up, you can run the following command instead, and `pysparklyr` will query the cluster to determine the correct Databricks Runtime version to use:

   ```
   pysparklyr::install_databricks(cluster_id = "<cluster-id>")
   ```

   If you want your project to connect later to a different cluster that has the same Databricks Runtime version than the one that you just specified, `pysparklyr` will use the same Python environment. If the new cluster has a different Databricks Runtime version, you should run the `pysparklyr::install_databricks` command again with the new Databricks Runtime version or cluster ID.
