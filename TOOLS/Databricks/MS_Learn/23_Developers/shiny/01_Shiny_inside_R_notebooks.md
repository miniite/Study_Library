---
id: "TOOLS/Databricks/MS_Learn/23_Developers/shiny/01_Shiny_inside_R_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shiny on Azure Databricks - Shiny inside R notebooks

[← overview](<_index.md>) · [Shiny on hosted RStudio Server →](<02_Shiny_on_hosted_RStudio_Server.md>) · section 1/4 of [Shiny on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to develop interactive applications on Azure Databricks using the Shiny package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny](https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Shiny package is included with Databricks Runtime. You can interactively develop and test Shiny applications inside Azure Databricks R notebooks similarly to hosted RStudio.

### Get started with Shiny inside R notebooks

Follow these steps to get started:

1. Create an R notebook.
2. Import the Shiny package and run the example app `01_hello` as follows:

   ```r
     library(shiny)
     runExample("01_hello")
   ```
3. When the app is ready, the output includes the Shiny app URL as a clickable link which opens a new tab. To share this app with other users, see [Share Shiny app URL](#share-shiny-app-url).

   ![Example Shiny app](<../../_media/shiny_01_notebook_410cd9_5a387b.png>)

Note

- Log messages appear in the command result, similar to the default log message (`Listening on http://0.0.0.0:5150`) shown in the example.
- To stop the Shiny application, click **Cancel**.
- The Shiny application uses the notebook R process. If you detach the notebook from the cluster, or if you cancel the cell running the application, the Shiny application terminates. You cannot run other cells while the Shiny application is running.

### Run Shiny apps from Databricks Git folders

You can run Shiny apps that are checked into [Databricks Git folders](<../repos.md>).

1. [Clone a remote Git repository](<../git_operations_with_repos/_index.md>).
2. Run the application.

   ```r
   library(shiny)
   runApp("006-tabsets")
   ```

### Run Shiny apps from files

If your Shiny application code is part of a project managed by version control, you can run it inside the notebook.

Note

You must use the absolute path or set the working directory with `setwd()`.

1. Check out the code from a repository using code similar to:

   ```
     %sh git clone https://github.com/rstudio/shiny-examples.git
     cloning into 'shiny-examples'...
   ```
2. To run the application, enter code similar to the following in another cell:

   ```r
   library(shiny)
   runApp("/databricks/driver/shiny-examples/007-widgets/")
   ```

### Share Shiny app URL

The Shiny app URL generated when you start an app is shareable with other users. Any Azure Databricks user with CAN ATTACH TO permission on the cluster can view and interact with the app as long as both the app and the cluster are running.

If the cluster that the app is running on terminates, the app is no longer accessible. You can [disable automatic termination](<../../18_Compute/configure/_index.md>) in the cluster settings.

If you attach and run the notebook hosting the Shiny app on a different cluster, the Shiny URL changes. Also, if you restart the app on the same cluster, Shiny might pick a different random port. To ensure a stable URL, you can set the `shiny.port` option, or, when restarting the app on the same cluster, you can specify the `port` argument.
