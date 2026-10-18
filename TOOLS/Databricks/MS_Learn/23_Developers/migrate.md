---
id: "TOOLS/Databricks/MS_Learn/23_Developers/migrate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to Databricks Connect for Python

**Learn page** · `upgrade-and-migration-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/migrate)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate to Databricks Connect for Python. Databricks Connect allows you to connect popular applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/migrate](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to migrate from Databricks Connect for Databricks Runtime 12.2 LTS and below to Databricks Connect for Databricks Runtime 13.3 LTS and above for Python. Databricks Connect enables you to connect popular IDEs, notebook servers, and custom applications to Azure Databricks clusters. See [Databricks Connect](<databricks_connect_fba110.md>).

Before you begin to use Databricks Connect, you must [set up the Databricks Connect client](<install_44c0b6.md>).

For the Scala version of this article, see [Migrate to Databricks Connect for Scala](<migrate_aa074e.md>).

## Migrate your Python project

To migrate your existing Python code project or coding environment from Databricks Connect for Databricks Runtime 12.2 LTS and below to Databricks Connect for Databricks Runtime 13.3 LTS and above:

1. Install the correct version of Python as listed in the [installation requirements](<install_44c0b6.md>) to match your Azure Databricks cluster, if it is not already installed locally.
2. Upgrade your Python virtual environment to use the correct version of Python to match your cluster, if needed. For instructions, see your virtual environment provider's documentation.
3. With your virtual environment activated, uninstall PySpark from your virtual environment:

   ```bash
   pip3 uninstall pyspark
   ```
4. With your virtual environment still activated, uninstall Databricks Connect for Databricks Runtime 12.2 LTS and below:

   ```bash
   pip3 uninstall databricks-connect
   ```
5. With your virtual environment still activated, install Databricks Connect for Databricks Runtime 13.3 LTS and above:

   ```bash
   pip3 install --upgrade "databricks-connect==14.0.*"  # Or X.Y.* to match your cluster version.
   ```

   Note

   Databricks recommends that you append the “dot-asterisk” notation to specify `databricks-connect==X.Y.*` instead of `databricks-connect=X.Y`, to make sure that the most recent package is installed. While this is not a requirement, it helps make sure that you can use the latest supported features for that cluster.
6. Update your Python code to initialize the `spark` variable (which represents an instantiation of the `DatabricksSession` class, similar to `SparkSession` in PySpark). See [Compute configuration for Databricks Connect](<cluster_config/_index.md>).
7. Migrate your RDD APIs to use DataFrame APIs, and migrate your `SparkContext` to use alternatives.

## Set Hadoop configurations

On the client you can set Hadoop configurations using the `spark.conf.set` API, which applies to SQL and DataFrame operations. Hadoop configurations set on the `sparkContext` must be set in the cluster configuration or using a notebook. This is because configurations set on `sparkContext` are not tied to user sessions but apply to the entire cluster.
