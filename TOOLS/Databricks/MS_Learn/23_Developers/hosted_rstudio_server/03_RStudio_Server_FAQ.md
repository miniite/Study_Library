---
id: "TOOLS/Databricks/MS_Learn/23_Developers/hosted_rstudio_server/03_RStudio_Server_FAQ"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a Databricks-hosted RStudio Server - RStudio Server FAQ

[← RStudio Workbench (formerly RStudio Server Pro)](<02_RStudio_Workbench_formerly_RStudio.md>) · [Alternatives to hosted RStudio Server →](<04_Alternatives_to_hosted_RStudio_Ser.md>) · section 3/4 of [Connect to a Databricks-hosted RStudio Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Databricks-hosted RStudio Server is deprecated. Learn about how you might be impacted and alternative solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server](https://learn.microsoft.com/en-us/azure/databricks/sparkr/hosted-rstudio-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### What is the difference between RStudio Server Open Source Edition and RStudio Workbench?

RStudio Workbench supports a wide range of enterprise features that are not available on the Open Source Edition. You can see the feature comparison on [RStudio's website](https://www.rstudio.com/products/rstudio/#Server).

In addition, RStudio Server Open Source Edition is distributed under the [GNU Affero General Public License (AGPL)](https://www.gnu.org/licenses/agpl-3.0.en.html), while the Pro version comes with a commercial license for organizations that are not able to use AGPL software.

Finally, RStudio Workbench comes with professional and enterprise support from RStudio, PBC, while RStudio Server Open Source Edition comes with no support.

### Can I use my RStudio Workbench (RStudio Server Pro) license on Azure Databricks?

Yes, if you already have a Pro or Enterprise license for RStudio Server, you can use that license on Azure Databricks. See [RStudio Workbench (formerly RStudio Server Pro)](#rsp) to learn how to set up RStudio Workbench on Azure Databricks.

### Where does RStudio Server run? Do I need to manage any additional services/servers?

As you can see on the diagram in [RStudio Server integration](#rsf), the RStudio Server daemon runs on the driver (master) node of your Azure Databricks cluster. With RStudio Server Open Source Edition, you do not need to run any additional servers or services. However, for RStudio Workbench, you must manage a separate instance that runs RStudio License Server.

### Can I use RStudio Server on a standard cluster?

Note

This page describes the legacy clusters UI. For information about the new clusters UI, including terminology changes for cluster access modes, see [Compute configuration reference](<../../18_Compute/configure/_index.md>). For a comparison of the new and legacy cluster types, see [Clusters UI changes and cluster access modes](https://learn.microsoft.com/en-us/azure/databricks/archive/compute/cluster-ui-preview).

Yes, you can.

### Can I use RStudio Server on a cluster with auto termination?

No, you can't use RStudio when auto termination is enabled. Auto termination can purge unsaved user scripts and data inside an RStudio session. To protect users against this unintended data loss scenario, RStudio is disabled on such clusters by default.

For customers who require cleaning up cluster resources when they are not used, Databricks recommends using [cluster APIs](https://docs.databricks.com/api/workspace/clusters) to clean up RStudio clusters based on a schedule.

### How should I persist my work on RStudio?

Databricks recommends that you persist your work using a version control system from RStudio. RStudio has support for various version control systems and allows you to check in and manage your projects. If you do not persist your code using one of the following options, you risk losing your work if a workspace admin restarts or terminates the cluster.

One option is to save your files (code or data) to the workspace or a volume. For example, if you save a file under `/Workspace/` the files will not be deleted when your cluster is terminated or restarted.

Another option is to save the R notebook to your local file system by exporting it as `Rmarkdown`, then later importing the file into the RStudio instance. The blog [Sharing R Notebooks using RMarkdown](https://databricks.com/blog/2018/07/06/sharing-r-notebooks-using-rmarkdown.html) describes the steps in more detail.

### How do I start a `SparkR` session?

Important

SparkR in Databricks is [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver#platform-feature-lifecycle) in Databricks Runtime 16.0 and above.

`SparkR` is contained in Databricks Runtime, but you must load it into RStudio. Run the following code inside RStudio to initialize a `SparkR` session.

```r
library(SparkR)

sparkR.session()
```

If there is an error importing the `SparkR` package, run `.libPaths()` and verify that `/home/ubuntu/databricks/spark/R/lib` is included in the result.

If it is not included, check the content of `/usr/lib/R/etc/Rprofile.site`. List `/home/ubuntu/databricks/spark/R/lib/SparkR` on the driver to verify that the `SparkR` package is installed.

### How do I start a `sparklyr` session?

The `sparklyr` package must be installed on the cluster. Use one of the following methods to install the `sparklyr` package:

- As an Azure Databricks library
- `install.packages()` command
- RStudio package management UI

```r
library(sparklyr)

sc <- spark_connect(method = "databricks")
```

### How does RStudio integrate with Azure Databricks R notebooks?

You can move your work between notebooks and RStudio through version control.

### What is the working directory?

When you start a project in RStudio, you choose a working directory. By default this is the home directory on the driver (master) container where RStudio Server is running. You can change this directory if you want.

### Can I launch Shiny Apps from RStudio running on Azure Databricks?

Yes, you can develop and view [Shiny applications inside RStudio Server on Databricks](<../shiny/_index.md>).

### I can't use terminal or git inside RStudio on Azure Databricks. How can I fix that?

Make sure that you have disabled websockets. In RStudio Server Open Source Edition, you can do this from the UI.

![RStudio Session](<../../_media/rstudio_terminal_options_04d1a4_a79d33.png>)

In RStudio Server Pro, you can add `allow-terminal-websockets=0` to `/etc/rstudio/rsession.conf` to disable websockets for all users.

### I don't see the Apps tab under cluster details.

This feature is not available to all customers. You must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
