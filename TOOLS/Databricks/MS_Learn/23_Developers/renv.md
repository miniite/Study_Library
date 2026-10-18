---
id: "TOOLS/Databricks/MS_Learn/23_Developers/renv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/renv"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# renv on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sparkr/renv)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to utilize the third party R package renv to save and restore environment state on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/renv](https://learn.microsoft.com/en-us/azure/databricks/sparkr/renv); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[renv](https://rstudio.github.io/renv/articles/renv.html) is an R package that lets users manage R dependencies specific to the notebook.

Using `renv`, you can create and manage the R library environment for your project, save the state of these libraries to a `lockfile`, and later restore libraries as required. These tools can help make projects more isolated, portable, and reproducible.

## Install `renv`

You can install `renv` as a [cluster-scoped library](<../18_Compute/cluster_libraries.md>) or as a [notebook-scoped library](<../18_Compute/notebooks_r_libraries.md>). To install `renv` as a notebook-scoped library, use:

```r
require(devtools)

install_version(
  package = "renv",
  repos   = "http://cran.us.r-project.org"
)
```

Databricks recommends using a CRAN snapshot as the repository to [fix the package version](https://learn.microsoft.com/en-us/azure/databricks/kb/r/pin-r-packages).

## Initialize `renv` session with pre-installed R libraries

The first step when using `renv` is to initialize a session using `renv::init()`. Set `libPaths` to change the default download location to be your [R notebook-scoped library path](<../18_Compute/notebooks_r_libraries.md>).

```r
renv::init(settings = list(external.libraries=.libPaths()))
.libPaths(c(.libPaths()[2], .libPaths()))
```

## Use `renv` to install additional packages

You can now use `renv`'s API to install and remove R packages. For example, to install the latest version of `digest`, run the following inside of a notebook cell.

```r
renv::install("digest")
```

To install an old version of `digest`, run the following inside of a notebook cell.

```r
renv::install("digest@0.6.18")
```

To install `digest` from GitHub, run the following inside of a notebook cell.

```r
renv::install("eddelbuettel/digest")
```

To install a package from Bioconductor, run the following inside of a notebook cell.

```r
# (note: requires the BiocManager package)
renv::install("bioc::Biobase")
```

Note that the `renv::install` API uses the [`renv` Cache](#cache).

## Use `renv` to save your R notebook environment to a volume

Run the following command once before saving the environment.

```r
renv::settings$snapshot.type("all")
```

This sets `renv` to snapshot all packages that are installed into `libPaths`, not just the ones that are currently used in the notebook. See [renv documentation](https://rstudio.github.io/renv/reference/snapshot.html#snapshot-type) for more information.

Now you can run the following inside of a notebook cell to save the current state of your environment.

```r
renv::snapshot(lockfile="/Volumes/my_catalog/my_schema/my_volume/renv.lock", force=TRUE)
```

This updates the `lockfile` by capturing all packages installed on `libPaths`. It also moves your `lockfile` from the local filesystem to a Unity Catalog [volume](<../06_Data_guides/volumes/_index.md>), where it persists even if your cluster terminates or restarts.

## Reinstall a `renv` environment given a `lockfile` from a volume

First, make sure that your new cluster is running an identical Databricks Runtime version as the one you first created the `renv` environment on. This ensures that the pre-installed R packages are identical. You can find a list of these in each runtime's [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). After you [Install `renv`](#installRenv), run the following inside of a notebook cell.

```r
renv::init(settings = list(external.libraries=.libPaths()))
.libPaths(c(.libPaths()[2], .libPaths()))
renv::restore(lockfile="/Volumes/my_catalog/my_schema/my_volume/renv.lock", exclude=c("Rserve", "SparkR"))
```

This copies your `lockfile` from the volume into the local file system and then restores any packages specified in the `lockfile`.

Note

To avoid missing repository errors, exclude the `Rserve` and `SparkR` packages from package restoration. Both of these packages are pre-installed in all runtimes.

## `renv` Cache

A very useful feature of `renv` is its [global package cache](https://rstudio.github.io/renv/articles/renv.html#cache-1), which is shared across all `renv` projects on the cluster. It speeds up installation times and saves disk space. The `renv` cache does not cache packages downloaded via the `devtools` API or `install.packages()` with any additional arguments other than `pkgs`.
