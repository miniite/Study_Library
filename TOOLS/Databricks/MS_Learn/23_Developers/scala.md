---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/languages/scala"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for Scala developers

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/languages/scala)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about developing notebooks and jobs in Azure Databricks using the Scala language. This article provides links to tutorials and key references and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/languages/scala](https://learn.microsoft.com/en-us/azure/databricks/languages/scala); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides a guide to developing notebooks and jobs in Azure Databricks using the Scala language. The first section provides links to tutorials for common workflows and tasks. The second section provides links to APIs, libraries, and key tools.

A basic workflow for getting started is:

- [Import code and run it using an interactive Databricks notebook](#manage-code-with-notebooks-and-databricks-git-folders): Either import your own code from files or Git repos or try a tutorial listed below.
- [Run your code on a cluster](#clusters-and-libraries): Either create a cluster of your own or ensure that you have permissions to use a shared cluster. Attach your notebook to the cluster and run the notebook.

Beyond this, you can branch out into more specific topics:

- [Work with larger data sets](#scala-api) using Apache Spark
- [Add visualizations](#visualizations)
- [Automate your workload](#jobs) as a job
- [Develop in IDEs](#ides-tools-sdks)

## Tutorials

The tutorials below provide example code and notebooks to learn about common workflows. See [Import a notebook](<../20_Notebooks/notebook_export_import.md#import-notebook>) for instructions on importing notebook examples into your workspace.

- [Tutorial: Load and transform data using Apache Spark DataFrames](<../22_Apache_Spark/dataframes/_index.md>)
- [Tutorial: Create and manage Delta Lake tables](<../21_Tables/tutorial/_index.md>) provides Scala examples.
- [Use XGBoost on Azure Databricks](<../15_Machine_learning/xgboost.md>) provides a Scala example.

## Reference

The below subsections list key features and tips to help you begin developing in Azure Databricks with Scala.

### Scala API

These links provide an introduction to and reference for the Apache Spark Scala API.

- [Tutorial: Load and transform data using Apache Spark DataFrames](<../22_Apache_Spark/dataframes/_index.md>)
- [Query JSON strings](<../06_Data_guides/json_7fa334/_index.md>)
- [Introduction to Structured Streaming](<../22_Apache_Spark/examples_61aef0.md>)
- [Apache Spark Core API reference](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/index.html)
- [Apache Spark ML API reference](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/ml/index.html)

### Manage code with notebooks and Databricks Git folders

[Databricks notebooks](<../20_Notebooks/notebooks.md>) support Scala. These notebooks provide functionality similar to that of Jupyter, but with additions such as built-in visualizations using big data, Apache Spark integrations for debugging and performance monitoring, and MLflow integrations for tracking machine learning experiments. Get started by [importing a notebook](<../20_Notebooks/notebook_export_import.md#import-notebook>). Once you have access to a cluster, you can [attach a notebook](<../20_Notebooks/notebook_compute.md#attach>) to the cluster and [run the notebook](<../20_Notebooks/run_notebook.md>).

Tip

To reset the state of your notebook, restart the kernel. For Jupyter users, the "restart kernel" option in Jupyter corresponds to starting a new session in Databricks. To restart the kernel in a notebook, click the [compute selector](<../20_Notebooks/basic_editing/_index.md>) in the notebook toolbar and hover over the attached cluster or SQL warehouse in the list to display a side menu. Select **New session**. This starts a new session, which restarts the process.

[Databricks Git folders](<repos.md>) allow users to synchronize notebooks and other files with Git repositories. Databricks Git folders help with code versioning and collaboration, and it can simplify importing a full repository of code into Azure Databricks, viewing past notebook versions, and integrating with IDE development. Get started by [cloning a remote Git repository](<git_operations_with_repos/_index.md>). You can then open or create notebooks with the repository clone, [attach the notebook](<../20_Notebooks/notebook_compute.md#attach>) to a cluster, and [run the notebook](<../20_Notebooks/run_notebook.md>).

### Clusters and libraries

Azure Databricks [compute](<../18_Compute/compute.md>) provides compute management for clusters of any size: from single node clusters up to large clusters. You can customize cluster hardware and libraries according to your needs. Data scientists generally begin work either by [creating a cluster](<../18_Compute/configure/_index.md>) or using an existing [shared cluster](<../18_Compute/use_compute.md>). Once you have access to a cluster, you can [attach a notebook](<../20_Notebooks/notebook_compute.md#attach>) to the cluster or run a job on the cluster.

- For small workloads which only require single nodes, data scientists can use [single node compute](<../18_Compute/configure/_index.md>) for cost savings.
- For detailed tips, see [Classic compute configuration best practices](<../18_Compute/cluster_config_best_practices/_index.md>)
- Administrators can set up [cluster policies](<../25_Administration/policies/_index.md>) to simplify and guide cluster creation.

Azure Databricks clusters use a Databricks Runtime, which provides many popular libraries out-of-the-box, including Apache Spark, Delta Lake, and more. You can also install additional third-party or custom libraries to use with notebooks and jobs.

- Start with the default libraries in the [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). For full lists of pre-installed libraries, see [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).
- You can also [install Scala libraries in a cluster](<../18_Compute/package_repositories.md#maven-libraries>).
- For more details, see [Install libraries](<../18_Compute/libraries/_index.md>).

### Visualizations

Azure Databricks Scala notebooks have built-in support for many types of [visualizations](<../06_Data_guides/visualizations.md>). You can also use legacy visualizations:

- [Visualization overview](<../06_Data_guides/legacy_visualizations/07_Visualizations_in_R.md#visualizations-in-scala>)
- [Visualization deep dive in Scala](https://learn.microsoft.com/en-us/azure/databricks/visualizations/charts-and-graphs-scala)

### Interoperability

This section describes features that support interoperability between Scala and SQL.

- [User-defined functions](<scala_344b6f/_index.md>)
- [User-defined aggregate functions](<aggregate_scala.md>)

### Jobs

You can automate Scala workloads as scheduled or triggered [jobs](<../07_Data_Engineering/jobs.md>) in Azure Databricks. Jobs can run notebooks and JARs.

- For details on creating a job via the UI, see [Configure and edit Lakeflow Jobs](<../07_Data_Engineering/configure_job/_index.md>).
- The [Databricks SDKs](<sdks.md>) allow you to create, edit, and delete jobs programmatically.
- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) provides a convenient command line interface for automating jobs.

### IDEs, developer tools, and SDKs

In addition to developing Scala code within Azure Databricks notebooks, you can develop externally using integrated development environments (IDEs) such as IntelliJ IDEA. To synchronize work between external development environments and Azure Databricks, there are several options:

- **Code**: You can synchronize code using Git. See [Azure Databricks Git folders](<repos.md>).
- **Libraries and jobs**: You can create libraries externally and upload them to Azure Databricks. Those libraries may be imported within Azure Databricks notebooks, or they can be used to create jobs. See [Install libraries](<../18_Compute/libraries/_index.md>) and [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>).
- **Remote machine execution**: You can run code from your local IDE for interactive development and testing. The IDE can communicate with Azure Databricks to execute large computations on Azure Databricks clusters. For example, you can use IntelliJ IDEA with [Databricks Connect](<databricks_connect_fba110.md>).

Databricks provides a set of SDKs which support automation and integration with external tooling. You can use the Databricks SDKs to manage resources like clusters and libraries, code and other workspace objects, workloads and jobs, and more. See the [Databricks SDKs](<sdks.md>).

For more information on IDEs, developer tools, and SDKs, see [Developer tools use cases](<dev_tools.md>).

## Additional resources

- The [Databricks Academy](https://databricks.com/learn/training/home) offers self-paced and instructor-led courses on many topics.
