---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python/02_Python_APIs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/languages/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for Python developers - Python APIs

[← Tutorials](<01_Tutorials.md>) · [Machine learning →](<03_Machine_learning.md>) · section 2/5 of [Azure Databricks for Python developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about developing notebooks and jobs in Azure Databricks using the Python language. This article provides links to tutorials and key references and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/languages/python](https://learn.microsoft.com/en-us/azure/databricks/languages/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python code that runs outside of Databricks can generally run within Databricks, and vice versa. If you have existing code, just import it into Databricks to get started. See [Manage code with notebooks and Databricks Git folders](#manage-code-with-notebooks-and-databricks-git-folders) below for details.

Databricks can run both single-machine and distributed Python workloads. For single-machine computing, you can use Python APIs and libraries as usual; for example, pandas and scikit-learn will “just work.” For distributed Python workloads, Databricks offers two popular APIs out of the box: PySpark and Pandas API on Spark.

### PySpark API

[PySpark](<../../22_Apache_Spark/pyspark.md>) is the official Python API for Apache Spark and combines the power of Python and Apache Spark. PySpark is more flexible than the Pandas API on Spark and provides extensive support and features for data science and engineering functionality such as Spark SQL, Structured Streaming, MLLib, and GraphX.

### Pandas API on Spark

Note

The [Koalas open-source project](https://koalas.readthedocs.io/) now recommends switching to the Pandas API on Spark. The Pandas API on Spark is available on clusters that run Databricks Runtime 10.0 and above. For clusters that run Databricks Runtime 9.1 LTS and below, use [Koalas](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/koalas) instead.

[pandas](https://pandas.pydata.org) is a Python package commonly used by data scientists for data analysis and manipulation. However, pandas does not scale out to big data. [Pandas API on Spark](<../../22_Apache_Spark/pandas_on_spark.md>) fills this gap by providing pandas-equivalent APIs that work on Apache Spark. This [open-source API](https://spark.apache.org/docs/latest/api/python/tutorial/pandas_on_spark/index.html) is an ideal choice for data scientists who are familiar with pandas but not Apache Spark.

### Manage code with notebooks and Databricks Git folders

[Databricks notebooks](<../../20_Notebooks/notebooks.md>) support Python. These notebooks provide functionality similar to that of Jupyter, but with additions such as built-in visualizations using big data, Apache Spark integrations for debugging and performance monitoring, and MLflow integrations for tracking machine learning experiments. Get started by [importing a notebook](<../../20_Notebooks/notebook_export_import.md#import-a-notebook>). Once you have access to a cluster, you can [attach a notebook](<../../20_Notebooks/notebook_compute.md>) to the cluster and [run the notebook](<../../20_Notebooks/run_notebook.md>).

Tip

To reset the state of your notebook, restart the iPython kernel. For Jupyter users, the "restart kernel" option in Jupyter corresponds to starting a new session in Databricks. To restart the kernel in a Python notebook, click the [compute selector](<../../20_Notebooks/basic_editing/_index.md>) in the notebook toolbar and hover over the attached cluster or SQL warehouse in the list to display a side menu. Select **New session**. This starts a new session, which restarts the Python process.

[Databricks Git folders](<../repos.md>) allow users to synchronize notebooks and other files with Git repositories. Databricks Git folders help with code versioning and collaboration, and it can simplify importing a full repository of code into Azure Databricks, viewing past notebook versions, and integrating with IDE development. Get started by [cloning a remote Git repository](<../git_operations_with_repos/_index.md>). You can then open or create notebooks with the repository clone, [attach the notebook](<../../20_Notebooks/notebook_compute.md>) to a cluster, and [run the notebook](<../../20_Notebooks/run_notebook.md>).

### Clusters and libraries

Azure Databricks [compute](<../../18_Compute/compute.md>) provides compute management for clusters of any size: from single node clusters up to large clusters. You can customize cluster hardware and libraries according to your needs. Data scientists will generally begin work either by [creating a cluster](<../../18_Compute/configure/_index.md>) or using an existing [shared cluster](<../../18_Compute/use_compute.md>). Once you have access to a cluster, you can [attach a notebook](<../../20_Notebooks/notebook_compute.md>) to the cluster or run a job on the cluster.

- For small workloads which only require single nodes, data scientists can use [single node compute](<../../18_Compute/configure/_index.md>) for cost savings.
- For detailed tips, see [Classic compute configuration best practices](<../../18_Compute/cluster_config_best_practices/_index.md>)
- Administrators can set up [cluster policies](<../../25_Administration/policies/_index.md>) to simplify and guide cluster creation.

Azure Databricks clusters use a Databricks Runtime, which provides many popular libraries out-of-the-box, including Apache Spark, Delta Lake, pandas, and more. You can also install additional third-party or custom Python libraries to use with notebooks and jobs.

- Start with the default libraries in the [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/). Use [Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>) for machine learning workloads. For full lists of pre-installed libraries, see [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).
- Customize your environment using [Notebook-scoped Python libraries](<../../18_Compute/notebooks_python_libraries/_index.md>), which allow you to modify your notebook or job environment with libraries from PyPI or other repositories. The `%pip install my_library` magic command installs `my_library` to all nodes in your currently attached cluster, yet does not interfere with other workloads on compute with standard access mode.
- Install non-Python libraries as [Compute-scoped libraries](<../../18_Compute/cluster_libraries.md>) as needed.
- For more details, see [Install libraries](<../../18_Compute/libraries/_index.md>).

## Visualizations

Azure Databricks Python notebooks have built-in support for many types of [visualizations](<../../06_Data_guides/visualizations.md>). You can also use [legacy visualizations](<../../06_Data_guides/legacy_visualizations/06_Visualizations_in_Python.md#visualizations-in-python>).

You can also visualize data using third-party libraries; some are pre-installed in the Databricks Runtime, but you can install custom libraries as well. Popular options include:

- [Bokeh](https://learn.microsoft.com/en-us/azure/databricks/visualizations/bokeh)
- [Matplotlib](https://learn.microsoft.com/en-us/azure/databricks/visualizations/matplotlib)
- [Plotly](https://learn.microsoft.com/en-us/azure/databricks/visualizations/plotly)

## Jobs

You can automate Python workloads as scheduled or triggered [jobs](<../../07_Data_Engineering/jobs.md>) in Databricks. Jobs can run notebooks, Python scripts, and Python wheel files.

- Create and update jobs using the [Databricks UI](<../../07_Data_Engineering/configure_job/_index.md>) or the [Databricks REST API](https://docs.databricks.com/api/workspace/jobs).
- The [Databricks Python SDK](<../sdk_python/_index.md>) allows you to create, edit, and delete jobs programmatically.
- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) provides a convenient command line interface for automating jobs.

Tip

To schedule a Python script instead of a notebook, use the `spark_python_task` field under `tasks` in the body of a create job request.
