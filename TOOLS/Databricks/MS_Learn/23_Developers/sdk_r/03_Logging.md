---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_r/03_Logging"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for R - Logging

[← Code examples](<02_Code_examples.md>) · [Testing →](<04_Testing.md>) · section 3/4 of [Databricks SDK for R](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use the Databricks SDK for R to automate Databricks operations using R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-r); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the popular `logging` package to log messages. This package provides support for multiple logging levels and custom log formats. You can use this package to log messages to the console or to a file. To log messages, do the following:

1. Install the `logging` package. For example, in RStudio Desktop, in the **Console** view (**View > Move Focus to Console**), run the following commands:

   ```r
   install.packages("logging")
   library(logging)
   ```
2. Bootstrap the logging package, set where to log the messages, and set the logging level. For example, the following code logs all `ERROR` messages and below to the `results.log` file.

   ```r
   basicConfig()
   addHandler(writeToFile, file="results.log")
   setLevel("ERROR")
   ```
3. Log messages as needed. For example, the following code logs any errors if the code cannot authenticate or list the names of the available clusters.

   ```r
   require(databricks)
   require(logging)

   basicConfig()
   addHandler(writeToFile, file="results.log")
   setLevel("ERROR")

   tryCatch({
     client <- DatabricksClient()
   }, error = function(e) {
     logerror(paste("Error initializing DatabricksClient(): ", e$message))
     return(NA)
   })

   tryCatch({
     list_clusters(client)[, "cluster_name"]
   }, error = function(e) {
     logerror(paste("Error in list_clusters(client): ", e$message))
     return(NA)
   })
   ```
