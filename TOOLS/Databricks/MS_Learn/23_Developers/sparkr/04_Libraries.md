---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sparkr/04_Libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for R developers - Libraries

[← Clusters](<03_Clusters.md>) · [Machine learning →](<05_Machine_learning.md>) · section 4/5 of [Azure Databricks for R developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to work with Apache Spark from R using SparkR, sparklyr, and RStudio in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/](https://learn.microsoft.com/en-us/azure/databricks/sparkr/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks clusters use the Databricks Runtime, which provides many popular libraries out-of-the-box, including Apache Spark, Delta Lake, and more. You can also install additional third-party or custom R packages into libraries to use with notebooks and jobs.

Start with the default libraries in the [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). Use [Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>) for machine learning workloads. For full lists of pre-installed libraries, see the “Installed R libraries” section for the target Databricks Runtime in [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

You can customize your environment by using [Notebook-scoped R libraries](<../../18_Compute/notebooks_r_libraries.md>), which allow you to modify your notebook or job environment with libraries from CRAN or other repositories. To do this, you can use the familiar [install.packages](https://www.rdocumentation.org/packages/utils/versions/3.6.2/topics/install.packages) function from `utils`. The following example installs the [Arrow R package](https://arrow.apache.org/docs/r/) from the default CRAN repository:

```r
install.packages("arrow")
```

If you need an older version than what is included in the Databricks Runtime, you can use a notebook to run [install\_version](https://www.rdocumentation.org/packages/devtools/versions/1.13.6/topics/install_version) function from `devtools`. The following example installs [dplyr](https://dplyr.tidyverse.org/) version 0.7.4 from CRAN:

```r
require(devtools)

install_version(
  package = "dplyr",
  version = "0.7.4",
  repos   = "http://cran.r-project.org"
)
```

Packages installed this way are available across a cluster. They are scoped to the user who installs them. This enables you to install multiple versions of the same package on the same compute without creating package conflicts.

You can install other libraries as [Compute-scoped libraries](<../../18_Compute/cluster_libraries.md>) as needed, for example from CRAN. To do this, in the cluster user interface, click **Libraries > Install new > CRAN** and specify the library's name. This approach is especially important for when you want to call user-defined functions with SparkR or sparklyr.

For more details, see [Install libraries](<../../18_Compute/libraries/_index.md>).

To install a [custom package](https://r-pkgs.org/) into a library:

1. Build your custom package from the command line or by using [RStudio](https://support.rstudio.com/hc/en-us/articles/200486488-Developing-Packages-with-the-RStudio-IDE).
2. Copy the custom package file from your development machine over to your Azure Databricks workspace. For options, see [Install libraries](<../../18_Compute/libraries/_index.md>).
3. Install the custom package into a library by running `install.packages`.

   For example, from a notebook in your workspace:

   ```r
   install.packages(
     pkgs  = "/path/to/tar/file/<custom-package>.tar.gz",
     type  = "source",
     repos = NULL
   )
   ```

   Or:

   ```bash
   %sh
   R CMD INSTALL /path/to/tar/file/<custom-package>.tar.gz
   ```

After you install a custom package into a library, add the library to the search path and then load the library with a single command.

For example:

```r
# Add the library to the search path one time.
.libPaths(c("/path/to/tar/file/", .libPaths()))

# Load the library. You do not need to add the library to the search path again.
library(<custom-package>)
```

To install a custom package as a library on *each* node in a cluster, you must use [What are init scripts?](<../../18_Compute/init_scripts.md>).

## Visualizations

Azure Databricks R notebooks support various types of visualizations using the `display` function.

- [Visualizations in R](<../../06_Data_guides/legacy_visualizations/07_Visualizations_in_R.md#visualizations-in-r>)

## Jobs

You can automate R workloads as scheduled or triggered notebook job in Azure Databricks.

- For details on creating a job via the UI, see [Configure and edit Lakeflow Jobs](<../../07_Data_Engineering/configure_job/_index.md>).
- The [Jobs API](https://docs.databricks.com/api/workspace/jobs) allows you to create, edit, and delete jobs.
- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) provides a convenient command line interface for calling the Jobs API.
