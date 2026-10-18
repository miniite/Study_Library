---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sparkr/03_Clusters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for R developers - Clusters

[← Manage code with notebooks and Databricks Git folders](<02_Manage_code_with_notebooks_and_Dat.md>) · [Libraries →](<04_Libraries.md>) · section 3/5 of [Azure Databricks for R developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to work with Apache Spark from R using SparkR, sparklyr, and RStudio in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/](https://learn.microsoft.com/en-us/azure/databricks/sparkr/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks [compute](<../../18_Compute/compute.md>) provide compute management for both single nodes and large clusters. You can customize cluster hardware and libraries according to your needs. Once you have access to a cluster, you can [attach a notebook](<../../20_Notebooks/notebook_compute.md#attach>) to the cluster or run a job on the cluster.

- For small workloads which only require single nodes, data scientists can use [single node compute](<../../18_Compute/configure/_index.md>) for cost savings.
- For detailed tips, see [Classic compute configuration best practices](<../../18_Compute/cluster_config_best_practices/_index.md>).
- Administrators can set up [cluster policies](<../../25_Administration/policies/_index.md>) to simplify and guide cluster creation.

### Single node R and distributed R

Azure Databricks clusters consist of an Apache Spark *driver* node and zero or more Spark *worker* (also known as *executor*) nodes. The driver node maintains attached notebook state, maintains the `SparkContext`, interprets notebook and library commands, and runs the Spark master that coordinates with Spark executors. Worker nodes run the Spark executors, one Spark executor per worker node.

A *single node* cluster has one driver node and no worker nodes, with Spark running in local mode to support access to tables managed by Azure Databricks. Single node clusters support RStudio, notebooks, and libraries, and are useful for R projects that don't depend on Spark for big data or parallel processing. See [Single-node compute](<../../18_Compute/configure/_index.md>).

For data sizes that R struggles to process (many gigabytes or petabytes), you should use multiple-node or *distributed* clusters instead. Distributed clusters have one driver node and one or more worker nodes. Distributed clusters support not only RStudio, notebooks, and libraries, but R packages such as SparkR and sparklyr, which are uniquely designed to use distributed clusters through the `SparkContext`. These packages provide familiar SQL and DataFrame APIs, which enable assigning and running various Spark tasks and commands in parallel across worker nodes. To learn more about sparklyr and SparkR, see [Comparing SparkR and sparklyr](<../../22_Apache_Spark/sparkr_vs_sparklyr.md>).

Some SparkR and sparklyr functions that take particular advantage of distributing related work across worker nodes include the following:

- [sparklyr::spark\_apply](https://spark.rstudio.com/guides/distributed-r.html): Runs arbitrary R code at scale within a cluster. This is especially useful for using functionality that is available only in R, or R packages that are not available in Apache Spark nor other Spark packages.
- [SparkR::dapply](https://spark.apache.org/docs/latest/api/R/reference/dapply.html): Applies the specified function to each partition of a `SparkDataFrame`.
- [SparkR::dapplyCollect](https://spark.apache.org/docs/latest/api/R/reference/dapplyCollect.html): Applies the specified function to each partition of a `SparkDataFrame` and collects the results back to R as a `data.frame`.
- [SparkR::gapply](https://spark.apache.org/docs/latest/api/R/reference/gapply.html): Groups a `SparkDataFrame` by using the specified columns and applies the specified R function to each group.
- [SparkR::gapplyCollect](https://spark.apache.org/docs/latest/api/R/reference/gapplyCollect.html): Groups a `SparkDataFrame` by using the specified columns, applies the specified R function to each group, and collects the result back to R as a `data.frame`.
- [SparkR::spark.lapply](https://spark.apache.org/docs/latest/api/R/reference/spark.lapply.html): Runs the specified function over a list of elements, distributing the computations with Spark.

For examples, see the notebook [Distributed R: User Defined Functions in Spark](https://www.databricks.com/notebooks/gallery/DistributedRUserDefinedFunctions.html).

### Databricks Container Services

[Databricks Container Services](<../../18_Compute/custom_containers/_index.md>) lets you specify a Docker image when you create a cluster. Databricks provides the [databricksruntime/rbase](https://hub.docker.com/r/databricksruntime/rbase) base image on Docker Hub as an example to launch a Databricks Container Services cluster with R support. See also the [Dockerfile](https://github.com/databricks/containers/blob/master/ubuntu/R/Dockerfile) that is used to generate this base image.
