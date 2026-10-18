---
id: "TOOLS/Databricks/MS_Learn/23_Developers/r/03_Step_4_Set_environment_variables_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for R - Step 4: Set environment variables for the workspace URL, access token, and cluster ID

[← Step 3: Add the Databricks Connect package and other dependencies](<02_Step_3_Add_the_Databricks_Connect.md>) · [overview ↑](<_index.md>) · section 3/3 of [Databricks Connect for R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use Databricks Connect for R. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/r/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks does not recommend that you hard-code sensitive or changing values such as your Azure Databricks workspace URL, Azure Databricks personal access token, or Azure Databricks cluster ID into your R scripts. Instead, store these values separately, for example in local environment variables. This tutorial uses RStudio Desktop's built-in support for storing environment variables in a `.Renviron` file.

1. Create an `.Renviron` file to store the environment variables, if this file does not already exist, and then open this file for editing: in the RStudio Desktop **Console**, run the following command:

   ```
   usethis::edit_r_environ()
   ```
2. In the `.Renviron` file that appears (**View > Move Focus to Source**), enter the following content. In this content, replace the following placeholders:

   - Replace `<workspace-url>` with your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
   - Replace `<personal-access-token>` with your Azure Databricks personal access token from Step 1.
   - Replace `<cluster-id>` with your cluster ID from this tutorial's requirements.

   ```
   DATABRICKS_HOST=<workspace-url>
   DATABRICKS_TOKEN=<personal-access-token>
   DATABRICKS_CLUSTER_ID=<cluster-id>
   ```
3. Save the `.Renviron` file.
4. Load the environment variables into R: on the main menu, click **Session > Restart R**.

![Set the environment variables for Databricks Connect](<../../_media/set_env_vars_rstudio_0e3559_e64c16.png>)

## Step 5: Add code

1. On the RStudio Desktop main menu, click **File > New File > R Script**.
2. Enter the following code into the file and then save the file (**File > Save**) as `demo.R`:

   ```r
   library(sparklyr)
   library(dplyr)
   library(dbplyr)

   sc <- sparklyr::spark_connect(
     master     = Sys.getenv("DATABRICKS_HOST"),
     cluster_id = Sys.getenv("DATABRICKS_CLUSTER_ID"),
     token      = Sys.getenv("DATABRICKS_TOKEN"),
     method     = "databricks_connect",
     envname    = "r-reticulate"
   )

   trips <- dplyr::tbl(
     sc,
     dbplyr::in_catalog("samples", "nyctaxi", "trips")
   )

   print(trips, n = 5)
   ```

## Step 6: Run the code

1. On the RStudio Desktop, in the toolbar for the `demo.R` file, click **Source**.

   ![Run the RStudio Desktop project](<../../_media/run_file_rstudio_3668e7_f114bc.png>)
2. In the **Console**, the first five rows of the `trips` table appear.
3. In the **Connections** view (**View > Show Connections**), you can explore available catalogs, schemas, tables, and views.

   ![The Connections view for the project](<../../_media/connections_view_rstudio_79e9c1_52936e.png>)

## Step 7: Debug the code

1. In the `demo.R` file, click the gutter next to `print(trips, n = 5)` to set a breakpoint.
2. In the toolbar for the `demo.R` file, click **Source**.
3. When the code pauses running at the breakpoint, you can inspect variable in the **Environment** view (**View > Show Environment**).
4. On the main menu, click **Debug > Continue**.
5. In the **Console**, the first five rows of the `trips` table appear.

![Debug the RStudio Desktop project](<../../_media/debug_project_rstudio_6e5cbb_c39708.png>)
