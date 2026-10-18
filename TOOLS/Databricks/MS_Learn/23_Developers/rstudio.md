---
id: "TOOLS/Databricks/MS_Learn/23_Developers/rstudio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/rstudio"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RStudio on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sparkr/rstudio)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to work with R using RStudio on Azure Databricks. RStudio is a popular integrated development environment (IDE) for R.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/rstudio](https://learn.microsoft.com/en-us/azure/databricks/sparkr/rstudio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use [RStudio](https://www.rstudio.com/), a popular integrated development environment (IDE) for R, to connect to Azure Databricks compute resources within Azure Databricks workspaces from your local development machine.

## Set up RStudio Desktop

To set up RStudio Desktop on your local development machine:

1. [Download and install R 3.3.0 or higher](https://cran.rstudio.com/).
2. [Download and install RStudio Desktop](https://posit.co/download/rstudio-desktop/).
3. Start RStudio Desktop.

(Optional) To create an RStudio project:

1. Start RStudio Desktop.
2. Click **File > New Project**.
3. Select **New Directory > New Project**.
4. Choose a new directory for the project, and then click **Create Project**.

To create an R script:

1. With the project open, click **File > New File > R Script**.
2. Click **File > Save As**.
3. Name the file, and then click **Save**.

## Connect to Databricks

To use [RStudio Desktop](https://posit.co/download/rstudio-desktop/) to connect to a remote Azure Databricks cluster or SQL warehouse from your local development machine, use an ODBC connection and call ODBC package functions for R.

Note

You cannot use packages such as [SparkR](<../22_Apache_Spark/overview.md>) or [sparklyr](<../22_Apache_Spark/sparklyr.md>) in this RStudio Desktop scenario, unless you also use [Databricks Connect](<databricks_connect_fba110.md>).

To connect to the remote Azure Databricks cluster or SQL warehouse through ODBC for R:

1. Get the **Server hostname**, **Port**, and **HTTP path** values for your remote [cluster](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) or [SQL warehouse](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) For a cluster, these values are on the **JDBC/ODBC** tab of **Advanced options**. For a SQL warehouse, these values are on the **Connection details** tab.
2. Get an Azure Databricks [personal access token](<pat/_index.md>).

   Note

   As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).
3. [Install and configure the Databricks ODBC driver](<download.md>) for your operating system.
4. Set up an ODBC Data Source Name (DSN) to your remote cluster or SQL warehouse for [Windows](<dsn.md#windows>), [macOS](<dsn.md#macos>), or [Linux](<dsn.md#linux>), based on your local machine's operating system.
5. From the RStudio console (**View > Move Focus to Console**), install the [odbc](https://solutions.rstudio.com/db/r-packages/odbc/) and [DBI](https://dbi.r-dbi.org/) packages from [CRAN](http://cran.us.r-project.org):

   ```r
   require(devtools)

   install_version(
     package = "odbc",
     repos   = "http://cran.us.r-project.org"
   )

   install_version(
     package = "DBI",
     repos   = "http://cran.us.r-project.org"
   )
   ```
6. In your R script (**View > Move Focus to Source**), load the installed `odbc` and `DBI` packages:

   ```r
   library(odbc)
   library(DBI)
   ```
7. Call the ODBC version of the [dbConnect](https://rdrr.io/cran/odbc/man/dbConnect-OdbcDriver-method.html) function in the `DBI` package, specifying the `odbc` driver in the `odbc` package and the ODBC DSN that you created, for example, an ODBC DSN of `Databricks`.

   ```r
   conn = dbConnect(
     drv = odbc(),
     dsn = "Databricks"
   )
   ```
8. Call an operation through the ODBC DSN, for example a `SELECT` statement through the [dbGetQuery](https://www.rdocumentation.org/packages/DBI/versions/0.5-1/topics/dbGetQuery) function in the `DBI` package, specifying the name of the connection variable and the `SELECT` statement itself, for example from a table named `diamonds` in a schema (database) named `default`:

   ```r
   print(dbGetQuery(conn, "SELECT * FROM default.diamonds LIMIT 2"))
   ```

The complete R script is as follows:

```r
library(odbc)
library(DBI)

conn = dbConnect(
  drv = odbc(),
  dsn = "Databricks"
)

print(dbGetQuery(conn, "SELECT * FROM default.diamonds LIMIT 2"))
```

To run the script, in source view, click **Source**. The results for the preceding R script are as follows:

```
  _c0 carat     cut color clarity depth table price    x    y    z
1   1  0.23   Ideal     E     SI2  61.5    55   326 3.95 3.98 2.43
2   2  0.21 Premium     E     SI1  59.8    61   326 3.89 3.84 2.31
```
