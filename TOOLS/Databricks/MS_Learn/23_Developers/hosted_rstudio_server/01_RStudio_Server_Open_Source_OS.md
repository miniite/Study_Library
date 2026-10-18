---
id: "TOOLS/Databricks/MS_Learn/23_Developers/hosted_rstudio_server/01_RStudio_Server_Open_Source_OS"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Databricks-hosted RStudio Server - RStudio Server Open Source (OS)

[← overview](<_index.md>) · [RStudio Workbench (formerly RStudio Server Pro) →](<02_RStudio_Workbench_formerly_RStudio.md>) · section 1/4 of [Connect to a Databricks-hosted RStudio Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Databricks-hosted RStudio Server is deprecated. Learn about how you might be impacted and alternative solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server](https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[RStudio Server Open Source](https://posit.co/download/rstudio-server/) is preinstalled on Azure Databricks clusters that use Databricks Runtime for Machine Learning (Databricks Runtime ML).

### Requirements

- The cluster must be an all-purpose cluster.
- You must have CAN ATTACH TO permission for that cluster. The cluster admin can grant you this permission. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>).

- The cluster *must not* have [table access control](<../../27_Unity_Catalog/object_privileges/_index.md>), [automatic termination](<../../18_Compute/clusters_manage/03_Terminate_a_compute.md#automatic-termination>), or [credential passthrough](https://learn.microsoft.com/en-us/azure/databricks/archive/credential-passthrough/) enabled.

- The cluster *must not* use the **Standard** [access mode](<../../18_Compute/configure/_index.md>).
- The cluster *must not* have the Spark configuration `spark.databricks.pyspark.enableProcessIsolation` set to `true`.
- You must have an RStudio Server floating Pro license to use the Pro edition.

Note

Although the cluster can use an [access mode](<../../18_Compute/configure/_index.md>) that supports Unity Catalog, you cannot use RStudio Server from that cluster to access data in Unity Catalog.

### Open RStudio Server

To open RStudio Server OS on a Databricks cluster, do the following:

1. Open the cluster's details page.
2. Start the cluster, and then click the **Apps** tab:

   ![Cluster Apps tab](<../../_media/rstudio_apps_ui_ae67ba_251c97.png>)
3. On the **Apps** tab, click the **Set up RStudio** button. This generates a one-time password for you. Click the **show** link to display it and copy the password.
4. Click the **Open RStudio** link to open the UI in a new tab. Enter your username and password in the login form and sign in.
5. From the RStudio UI, you can import the `SparkR` package and set up a `SparkR` session to launch Spark jobs on your cluster.

   ```r
   library(SparkR)

   sparkR.session()

   # Query the first two rows of a table named "diamonds" in a
   # schema (database) named "default" and display the query result.
   df <- SparkR::sql("SELECT * FROM default.diamonds LIMIT 2")
   showDF(df)
   ```

   ![RStudio Open Source Edition session](<../../_media/rstudio_session_ui_67c581_d6d7d8.png>)
6. You can also attach the [sparklyr](<../../22_Apache_Spark/sparklyr.md>) package and set up a Spark connection.

   ```r
   library(sparklyr)

   sc <- spark_connect(method = "databricks")

   # Query a table named "diamonds" and display the first two rows.
   df <- spark_read_table(sc = sc, name = "diamonds")
   print(x = df, n = 2)
   ```

   ![RStudio Open Source Edition sparklyr connection](<../../_media/rstudio_session_ui_sparklyr_f72da8_13f7bc.png>)

### RStudio Server integration

When you use RStudio Server on Azure Databricks, the RStudio Server Daemon runs on the driver node of an Azure Databricks cluster. The RStudio web UI is proxied through Azure Databricks webapp, which means that you do not need to make any changes to your cluster network configuration. This diagram demonstrates the RStudio integration component architecture.

![Architecture of RStudio on Databricks](<../../_media/rstudio_architecture_89dd3f_d49ea4.png>)

Warning

Azure Databricks proxies the RStudio web service from port 8787 on the cluster's Spark driver. This web proxy is intended for use only with RStudio. If you launch other web services on port 8787, you might expose your users to potential security exploits.
Neither Databricks nor Microsoft is responsible for any issues that result from the installation of unsupported software on a cluster.
