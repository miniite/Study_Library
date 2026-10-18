---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_r/01_Requirements_Get_started_with_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for R - Requirements + Get started with the Databricks SDK for R

[← overview](<_index.md>) · [Code examples →](<02_Code_examples.md>) · section 1/4 of [Databricks SDK for R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use the Databricks SDK for R to automate Databricks operations using R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To use the Databricks SDK for R, your development machine must have:

- An Azure Databricks [personal access token](<../pat/_index.md>) for the target Azure Databricks workspace that you want to automate.

  Note

  The Databricks SDK for R supports Azure Databricks personal access token authentication only.
- R, and optionally an R-compatible integrated development environment (IDE). Databricks recommends [RStudio Desktop](https://posit.co/download/rstudio-desktop) and uses it in this article's instructions.

1. Make your Azure Databricks workspace URL and personal access token available to your R project's scripts. For example, you can add the following to an R project's `.Renviron` file. Replace `<your-workspace-url>` with your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`. Replace `<your-personal-access-token>` with your Azure Databricks personal access token, for example `dapi12345678901234567890123456789012`.

   ```
   DATABRICKS_HOST=<your-workspace-url>
   DATABRICKS_TOKEN=<your-personal-access-token>
   ```

   To create an Azure Databricks personal access token, follow the steps at [Create personal access tokens for workspace users](<../pat/_index.md>).

   For additional ways to provide your Azure Databricks workspace URL and personal access token, see [Authentication](https://github.com/databrickslabs/databricks-sdk-r#authentication) in the Databricks SDK for R repository in GitHub.

   Important

   Do not add `.Renviron` files to version control systems, as this risks exposing sensitive information such as Azure Databricks personal access tokens.
2. Install the Databricks SDK for R package. For example, in RStudio Desktop, in the **Console** view (**View > Move Focus to Console**), run the following commands, one at a time:

   ```r
   install.packages("devtools")
   library(devtools)
   install_github("databrickslabs/databricks-sdk-r")
   ```

   Note

   The Databricks SDK for R package is not available on CRAN.
3. Add code to reference the Databricks SDK for R and to list all of the clusters in your Azure Databricks workspace. For example, in a project's `main.r` file, the code might be as follows:

   ```r
   require(databricks)

   client <- DatabricksClient()

   list_clusters(client)[, "cluster_name"]
   ```
4. Run your script. For example, in RStudio Desktop, in the script editor with the a project's `main.r` file active, click **Source > Source** or **Source with Echo**.
5. The list of clusters appears. For example, in RStudio Desktop, this is in the **Console** view.
