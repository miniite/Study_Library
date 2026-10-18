---
id: "TOOLS/Databricks/MS_Learn/18_Compute/notebooks_r_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-r-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook-scoped R libraries

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-r-libraries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage R packages and notebook-scoped libraries in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-r-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-r-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Notebook-scoped R libraries enable you to create and modify custom R environments that are specific to a notebook session. When you install an R notebook-scoped library, only the current notebook and any jobs associated with that notebook have access to that library. Other notebooks attached to the same cluster are not affected.

Notebook-scoped libraries do not persist across sessions. You must reinstall notebook-scoped libraries at the beginning of each session, or whenever the notebook is detached from a cluster.

Notebook-scoped libraries libraries are automatically available on workers for [SparkR UDFs](https://spark.apache.org/docs/latest/sparkr.html#applying-user-defined-function).

To install libraries for all notebooks attached to a cluster, use cluster-installed libraries. See [Compute-scoped libraries](<cluster_libraries.md>).

## Install notebook-scoped libraries in R

You can use any familiar method of installing packages in R, such as [install.packages()](https://www.rdocumentation.org/packages/utils/versions/3.6.2/topics/install.packages), the [devtools APIs](https://cran.r-project.org/web/packages/devtools/devtools.pdf), or [Bioconductor](https://www.bioconductor.org/install/).

R packages are accessible to worker nodes as well as the driver node.

## Manage notebook-scoped libraries in R

### In this section:

- [Install a package](#install-a-package)
- [Remove an R package from a notebook environment](#remove-an-r-package-from-a-notebook-environment)

### Install a package

```r
require(devtools)

install_version(
  package = "caesar",
  repos   = "http://cran.us.r-project.org"
)
```

Databricks recommends using a CRAN snapshot as the repository to guarantee [reproducible results](https://learn.microsoft.com/en-us/azure/databricks/kb/r/pin-r-packages).

```r
devtools::install_github("klutometis/roxygen")
```

### Remove an R package from a notebook environment

To remove a notebook-scoped library from a notebook, use the `remove.packages()` command.

```r
remove.packages("caesar")
```

## Notebook-scoped R libraries with Spark UDFs

### In this section:

- [Notebook-scoped R libraries and SparkR](#notebook-scoped-r-libraries-and-sparkr)
- [Notebook-scoped R libraries and sparklyr](#notebook-scoped-r-libraries-and-sparklyr)
- [Library isolation and hosted RStudio](#library-isolation-and-hosted-rstudio)

### Notebook-scoped R libraries and SparkR

Notebook-scoped libraries are available on SparkR workers; just import a library to use it. For example, you can run the following to generate a caesar-encrypted message with a SparkR UDF:

```r
require(devtools)

install_version(
  package = "caesar",
  repos   = "http://cran.us.r-project.org"
)

library(SparkR)
sparkR.session()

hello <- function(x) {
  library(caesar)
  caesar("hello world")
}

spark.lapply(c(1, 2), hello)
```

### Notebook-scoped R libraries and sparklyr

By default, in `sparklyr::spark_apply()`, the `packages` argument is set to `TRUE`. This copies libraries in the current `libPaths` to the workers, allowing you to import and use them on workers. For example, you can run the following to generate a caesar-encrypted message with `sparklyr::spark_apply()`:

```r
require(devtools)

install_version(
  package = "caesar",
  repos   = "http://cran.us.r-project.org"
)

library(sparklyr)
sc <- spark_connect(method = 'databricks')

apply_caes <- function(x) {
  library(caesar)
  caesar("hello world")
}

sdf_len(sc, 5) %>%
  spark_apply(apply_caes)
```

If you do not want libraries to be available on workers, set `packages` to `FALSE`.

### Library isolation and hosted RStudio

RStudio creates a separate library path for each user; therefore users are isolated from each other. However, the library path is not available on workers. If you want to use a package inside SparkR workers in a job launched from RStudio, you need to install it using cluster libraries.

Alternatively, if you use sparklyr UDFs, packages installed inside RStudio are available to workers when using `spark_apply(..., packages = TRUE)`.

## Frequently asked questions (FAQ)

### How do I install a package on just the driver for all R notebooks?

Explicitly set the installation directory to `/databricks/spark/R/lib`. For example, with `install.packages()`, run `install.packages("pckg", lib="/databricks/spark/R/lib")`.
Packages installed in `/databricks/spark/R/lib` are shared across all notebooks on the cluster, but they are not accessible to SparkR workers. To share libraries across notebooks and also workers, use [cluster libraries](<cluster_libraries.md>).

### Are notebook-scoped libraries cached?

There is no caching implemented for notebook-scoped libraries on a cluster. If you install a package in a notebook, and another user installs the same package in another notebook on the same cluster, the package is downloaded, compiled, and installed again.
