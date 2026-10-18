---
id: "TOOLS/Databricks/MS_Learn/23_Developers/shiny/04_Frequently_asked_questions_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shiny on Azure Databricks - Frequently asked questions (FAQ)

[← Use Apache Spark inside Shiny apps](<03_Use_Apache_Spark_inside_Shiny_apps.md>) · [overview ↑](<_index.md>) · section 4/4 of [Shiny on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to develop interactive applications on Azure Databricks using the Shiny package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny](https://learn.microsoft.com/en-us/azure/databricks/sparkr/shiny); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Why is my Shiny app grayed out after some time?](#why-is-my-shiny-app-grayed-out-after-some-time)
- [Why does my Shiny viewer window disappear after a while?](#why-does-my-shiny-viewer-window-disappear-after-a-while)
- [Why do long Spark jobs never return?](#why-do-long-spark-jobs-never-return)
- [How can I avoid the timeout?](#how-can-i-avoid-the-timeout)
- [My app crashes immediately after launching, but the code appears to be correct. What's going on?](#my-app-crashes-immediately-after-launching-but-the-code-appears-to-be-correct-whats-going-on)
- [How many connections can be accepted for one Shiny app link during development?](#how-many-connections-can-be-accepted-for-one-shiny-app-link-during-development)
- [Can I use a different version of the Shiny package than the one installed in Databricks Runtime?](#can-i-use-a-different-version-of-the-shiny-package-than-the-one-installed-in-databricks-runtime)
- [How can I develop a Shiny application that can be published to a Shiny server and access data on Azure Databricks?](#how-can-i-develop-a-shiny-application-that-can-be-published-to-a-shiny-server-and-access-data-on-azure-databricks)
- [Can I develop a Shiny application inside an Azure Databricks notebook?](#can-i-develop-a-shiny-application-inside-an-azure-databricks-notebook)
- [How can I save the Shiny applications that I developed on hosted RStudio Server?](#how-can-i-save-the-shiny-applications-that-i-developed-on-hosted-rstudio-server)

### Why is my Shiny app grayed out after some time?

If there is no interaction with the Shiny app, the connection to the app closes after about 4 minutes.

To reconnect, refresh the Shiny app page. The dashboard state resets.

### Why does my Shiny viewer window disappear after a while?

If the Shiny viewer window disappears after idling for several minutes, it is due to the same timeout as the “gray out” scenario.

### Why do long Spark jobs never return?

This is also because of the idle timeout. Any Spark job running for longer than the previously mentioned timeouts is not able to render its result because the connection closes before the job returns.

### How can I avoid the timeout?

- There is a workaround suggested in [Feature request: Have client send keep alive message to prevent TCP timeout on some load balancers](https://github.com/rstudio/shiny/issues/2110#issuecomment-419971302) on Github. The workaround sends heartbeats to keep the WebSocket connection alive when the app is idle. However, if the app is blocked by a long running computation, this workaround does not work.
- Shiny does not support long running tasks. A Shiny blog post recommends using [promises and futures](https://blog.rstudio.com/2018/06/26/shiny-1-1-0/) to run long tasks asynchronously and keep the app unblocked. Here is an example that uses heartbeats to keep the Shiny app alive, and runs a long running Spark job in a `future` construct.

  ```r
  # Write an app that uses spark to access data on Databricks
  # First, install the following packages:
  install.packages('future')
  install.packages('promises')

  library(shiny)
  library(promises)
  library(future)
  plan(multisession)

  HEARTBEAT_INTERVAL_MILLIS = 1000  # 1 second

  # Define the long Spark job here
  run_spark <- function(x) {
    # Environment setting
    library("SparkR", lib.loc = "/databricks/spark/R/lib")
    sparkR.session()

    irisDF <- createDataFrame(iris)
    collect(irisDF)
    Sys.sleep(3)
    x + 1
  }

  run_spark_sparklyr <- function(x) {
    # Environment setting
    library(sparklyr)
    library(dplyr)
    library("SparkR", lib.loc = "/databricks/spark/R/lib")
    sparkR.session()
    sc <- spark_connect(method = "databricks")

    iris_tbl <- copy_to(sc, iris, overwrite = TRUE)
    collect(iris_tbl)
    x + 1
  }

  ui <- fluidPage(
    sidebarLayout(
      # Display heartbeat
      sidebarPanel(textOutput("keep_alive")),

      # Display the Input and Output of the Spark job
      mainPanel(
        numericInput('num', label = 'Input', value = 1),
        actionButton('submit', 'Submit'),
        textOutput('value')
      )
    )
  )
  server <- function(input, output) {
    #### Heartbeat ####
    # Define reactive variable
    cnt <- reactiveVal(0)
    # Define time dependent trigger
    autoInvalidate <- reactiveTimer(HEARTBEAT_INTERVAL_MILLIS)
    # Time dependent change of variable
    observeEvent(autoInvalidate(), {  cnt(cnt() + 1)  })
    # Render print
    output$keep_alive <- renderPrint(cnt())

    #### Spark job ####
    result <- reactiveVal() # the result of the spark job
    busy <- reactiveVal(0)  # whether the spark job is running
    # Launch a spark job in a future when actionButton is clicked
    observeEvent(input$submit, {
      if (busy() != 0) {
        showNotification("Already running Spark job...")
        return(NULL)
      }
      showNotification("Launching a new Spark job...")
      # input$num must be read outside the future
      input_x <- input$num
      fut <- future({ run_spark(input_x) }) %...>% result()
      # Or: fut <- future({ run_spark_sparklyr(input_x) }) %...>% result()
      busy(1)
      # Catch exceptions and notify the user
      fut <- catch(fut, function(e) {
        result(NULL)
        cat(e$message)
        showNotification(e$message)
      })
      fut <- finally(fut, function() { busy(0) })
      # Return something other than the promise so shiny remains responsive
      NULL
    })
    # When the spark job returns, render the value
    output$value <- renderPrint(result())
  }
  shinyApp(ui = ui, server = server)
  ```
- There is a hard limit of 12 hours since the initial page load after which any connection, even if active, will be terminated. You must refresh the Shiny app to reconnect in these cases. However, the underlying WebSocket connection can close at any time by a variety of factors including network instability or computer sleep mode. Databricks recommends rewriting Shiny apps such that they do not require a long-lived connection and do not over-rely on session state.

### My app crashes immediately after launching, but the code appears to be correct. What's going on?

There is a 50 MB limit on the total amount of data that can be displayed in a Shiny app on Azure Databricks. If the application's total data size exceeds this limit, it will crash immediately after launching. To avoid this, Databricks recommends reducing the data size, for example by downsampling the displayed data or reducing the resolution of images.

### How many connections can be accepted for one Shiny app link during development?

Databricks recommends up to 20.

### Can I use a different version of the Shiny package than the one installed in Databricks Runtime?

Yes. See [Fix the Version of R Packages](https://learn.microsoft.com/en-us/azure/databricks/kb/r/pin-r-packages).

### How can I develop a Shiny application that can be published to a Shiny server and access data on Azure Databricks?

While you can access data naturally using SparkR or sparklyr during development and testing on Azure Databricks, after a Shiny application is published to a stand-alone hosting service, it cannot directly access the data and tables on Azure Databricks.

To enable your application to function outside Azure Databricks, you must rewrite how you access data. There are a few options:

- Use [JDBC/ODBC](<../../24_Technology_partners/jdbc_odbc_bi.md>) to submit queries to an Azure Databricks cluster.
- Use [Databricks Connect](<../databricks_connect_fba110.md>).
- Directly access data on object storage.

Databricks recommends that you work with your Azure Databricks solutions team to find the best approach for your existing data and analytics architecture.

### Can I develop a Shiny application inside an Azure Databricks notebook?

Yes, you can develop a Shiny application inside an Azure Databricks notebook.

### How can I save the Shiny applications that I developed on hosted RStudio Server?

You can either save your application code to a [workspace file](<../../06_Data_guides/files_9adc0c/_index.md>) or a Unity Catalog [volume](<../../06_Data_guides/volumes/_index.md>), or check your code into version control.
