---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/databricks_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample datasets

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to find and use sample datasets within your existing Azure Databricks workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets](https://learn.microsoft.com/en-us/azure/databricks/discover/databricks-datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are a variety of sample datasets provided by Azure Databricks and made available by third parties that you can use in your Azure Databricks [workspace](<../25_Administration/workspace.md>).

## Unity Catalog datasets

[Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) provides access to a number of sample datasets in the `samples` catalog. You can review these datasets in the [Catalog Explorer UI](<catalog_explorer.md>) and reference them directly in a [notebook](<../20_Notebooks/notebooks.md>) or in the [SQL editor](<../09_Data_warehousing/sql_editor.md>) by using the `<catalog-name>.<schema-name>.<table-name>` pattern.

The following table lists the available schemas in the `samples` catalog:

| Dataset | Description |
| --- | --- |
| [`databricks`](<databricks_datasets.md#databricks>) | File-based sample datasets for building data pipelines, in the `datasets` volume. |
| [`nyctaxi`](<databricks_datasets.md#nyctaxi>) | Taxi trip records for New York City. |
| [`tpcds_sf1`](<databricks_datasets.md#tpcds>) | Small-scale dataset (approximately 1 GB) from the [TPC-DS benchmark](https://www.tpc.org/tpcds/). |
| [`tpch`](<databricks_datasets.md#tpch>) | Large-scale dataset (approximately 1 TB) from the [TPC-H Benchmark](https://www.tpc.org/tpch/). |
| [`wanderbricks`](<wanderbricks_dataset.md>) | A simulated travel booking platform with users, properties, bookings, reviews, and more. |

### databricks

The `databricks` schema contains the `datasets` volume, which hosts a collection of Azure Databricks-provided file datasets that you can use to build and test data pipelines. To list the available datasets, run:

#### SQL

```sql
LIST '/Volumes/samples/databricks/datasets/'
```

#### Python

```python
display(dbutils.fs.ls("/Volumes/samples/databricks/datasets/"))
```

### nyctaxi

The `nyctaxi` schema contains the table `trips`, which has details about taxi rides in New York City. The following example returns the first 10 records in this table:

#### SQL

```sql
SELECT * FROM samples.nyctaxi.trips LIMIT 10
```

#### Python

```python
display(spark.read.table("samples.nyctaxi.trips").limit(10))
```

### tpcds\_sf1

The `tpcds_sf1` schema contains data from the [TPC-DS benchmark](https://www.tpc.org/tpcds/). To list the tables in this schema, run:

#### SQL

```sql
SHOW TABLES IN samples.tpcds_sf1;
```

#### Python

```python
display(spark.sql("SHOW TABLES IN samples.tpcds_sf1"))
```

For more guidance on how to use this dataset to evaluate system performance, see [Use the TPC-DS sample dataset to evaluate system performance](<../09_Data_warehousing/tpcds_eval.md>).

### tpch

The `tpch` schema contains data from the [TPC-H Benchmark](https://www.tpc.org/tpch/). To list the tables in this schema, run:

#### SQL

```sql
SHOW TABLES IN samples.tpch
```

#### Python

```python
display(spark.sql("SHOW TABLES IN samples.tpch"))
```

### wanderbricks

The `wanderbricks` schema contains a simulated travel booking platform dataset. For details about the `wanderbricks` dataset tables, see [Wanderbricks dataset](<wanderbricks_dataset.md>).

## Third-party sample datasets in CSV format

Azure Databricks has built-in tools to quickly upload third-party sample datasets as comma-separated values (CSV) files into Azure Databricks workspaces. Some popular third-party sample datasets available in CSV format:

| Sample dataset | To download the sample dataset as a CSV file… |
| --- | --- |
| [The Squirrel Census](https://www.thesquirrelcensus.com/data) | On the **Data** webpage, click **Park Data**, **Squirrel Data**, or **Stories**. |
| [OWID Dataset Collection](https://github.com/owid/owid-datasets) | In the GitHub repository, click the **datasets** folder. Click the subfolder that contains the target dataset, and then click the dataset's CSV file. |
| [Data.gov CSV datasets](https://catalog.data.gov/dataset/?res_format=CSV) | On the search results webpage, click the target search result, and next to the **CSV** icon, click **Download**. |
| [Diamonds](https://www.kaggle.com/datasets/shivam2503/diamonds) (Requires a [Kaggle](https://www.kaggle.com/account/login) account) | On the dataset's webpage, on the **Data** tab, on the **Data** tab, next to **diamonds.csv**, click the **Download** icon. |
| [NYC Taxi Trip Duration](https://www.kaggle.com/c/nyc-taxi-trip-duration) (Requires a [Kaggle](https://www.kaggle.com/account/login) account) | On the dataset's webpage, on the **Data** tab, next to **sample\_submission.zip**, click the **Download** icon. To find the dataset's CSV files, extracts the contents of the downloaded ZIP file. |

To use third-party sample datasets in your Azure Databricks workspace, do the following:

1. Follow the third-party's instructions to download the dataset as a CSV file to your local machine.
2. [Upload the CSV file](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table) from your local machine into your Azure Databricks workspace.
3. To work with the imported data, use Databricks SQL to [query the data](<../09_Data_warehousing/write_queries.md#create-a-query>). Or you can use a [notebook](<../20_Notebooks/notebooks.md>) to [load the data as a DataFrame](<../21_Tables/tutorial/_index.md>).

## Third-party sample datasets within libraries

Some third parties include sample datasets within [libraries](<../18_Compute/libraries/_index.md>), such as [Python Package Index (PyPI)](https://pypi.org/) packages or [Comprehensive R Archive Network (CRAN)](https://cran.r-project.org/) packages. For more information, see the library provider's documentation.

- To install a library on an Azure Databricks [cluster](<../18_Compute/compute.md>) by using the cluster user interface, see [Compute-scoped libraries](<../18_Compute/cluster_libraries.md>).
- To install a Python library by using an Azure Databricks [notebook](<../20_Notebooks/notebooks.md>), see [Notebook-scoped Python libraries](<../18_Compute/notebooks_python_libraries/_index.md>).
- To install an R library by using an Azure Databricks notebook, see [Notebook-scoped R libraries](<../18_Compute/notebooks_r_libraries.md>).

## Databricks datasets (databricks-datasets) mounted to DBFS

Azure Databricks recommends against using DBFS and mounted cloud object storage for most use cases in Unity Catalog-enabled Databricks workspaces. Some sample datasets mounted to [DBFS](<dbfs.md>) are available in Azure Databricks

Note

The availability and location of Databricks datasets are subject to change without notice.

### Browse DBFS mounted Databricks datasets

To browse these files from a Python, Scala, or R [notebook](<../20_Notebooks/notebooks.md>), you can use [Databricks Utilities (`dbutils`) reference](<../23_Developers/databricks_utils/_index.md>). The following code lists all of the available Databricks datasets.

#### Python

```python
display(dbutils.fs.ls('/databricks-datasets'))
```

#### Scala

```scala
display(dbutils.fs.ls("/databricks-datasets"))
```

#### R

```r
%fs ls "/databricks-datasets"
```
