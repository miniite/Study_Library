---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/basics/03_Create_a_DataFrame"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark basics - Create a DataFrame

[← Import data types](<02_Import_data_types.md>) · [Transform data with DataFrames →](<04_Transform_data_with_DataFrames.md>) · section 3/6 of [PySpark basics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Discover everything you need to know to quickly start using PySpark.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics](https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are several ways to create a DataFrame. Usually you define a DataFrame against a data source such as a table or collection of files. Then as described in the Apache Spark [fundamental concepts section](<../pyspark.md#spark-concepts>), use an action, such as `display`, to trigger the transformations to execute. The `display` method outputs DataFrames.

### Create a DataFrame with specified values

To create a DataFrame with specified values, use the `createDataFrame` method, where rows are expressed as a list of tuples:

```python
df_children = spark.createDataFrame(
  data = [("Mikhail", 15), ("Zaky", 13), ("Zoya", 8)],
  schema = ['name', 'age'])
display(df_children)
```

Notice in the output that the data types of columns of `df_children` are automatically inferred. You can alternatively specify the types by adding a schema. Schemas are defined using the `StructType` which is made up of `StructFields` that specify the name, data type and a boolean flag indicating whether they contain a null value or not. You must import data types from `pyspark.sql.types`.

```python
from pyspark.sql.types import StructType, StructField, StringType, IntegerType

df_children_with_schema = spark.createDataFrame(
  data = [("Mikhail", 15), ("Zaky", 13), ("Zoya", 8)],
  schema = StructType([
    StructField('name', StringType(), True),
    StructField('age', IntegerType(), True)
  ])
)
display(df_children_with_schema)
```

### Create a DataFrame from a table in Unity Catalog

To create a DataFrame from a table in Unity Catalog, use the `table` method identifying the table using the format `<catalog-name>.<schema-name>.<table-name>`. Click on **Catalog** on the left navigation bar to use **Catalog Explorer** to navigate to your table. Click it, then select **Copy table path** to insert the table path into the notebook.

The following example loads the table `samples.tpch.customer`, but you can alternatively provide the path to your own table.

```python
df_customer = spark.table('samples.tpch.customer')
display(df_customer)
```

### Create a DataFrame from an uploaded file

To create a DataFrame from a file you uploaded to Unity Catalog volumes, use the `read` property. This method returns a `DataFrameReader`, which you can then use to read the appropriate format. Because `read` is a transformation, Spark does not load data until you call an action such as `display`. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar and use the catalog browser to locate your file. Select it, then click **Copy path**.

The example below reads from a `*.csv` file, but `DataFrameReader` supports uploading files in many other formats. See [DataFrameReader methods](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader).

```python
# Assign this variable your full volume file path
volume_file_path = ""

df_csv = (spark.read
  .format("csv")
  .option("header", True)
  .option("inferSchema", True)
  .load(volume_file_path)
)
display(df_csv)
```

For more information about Unity Catalog volumes, see [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

### Create a DataFrame from a JSON response

To create a DataFrame from a JSON response payload returned by a REST API, use the Python `requests` package to query and parse the response. You must import the package to use it. This example uses data from the United States Food and Drug Administration's drug application database.

```python
import requests

# Download data from URL
url = "https://api.fda.gov/drug/drugsfda.json?limit=100"
response = requests.get(url)

# Create the DataFrame
df_drugs = spark.createDataFrame(response.json()["results"])
display(df_drugs)
```

Note

`createDataFrame` infers the schema from the Python objects, which can fail or assign incorrect types when the JSON contains deeply nested or irregular structures. For example, the `products` field in this dataset is an array of objects with further nested fields, such as `active_ingredients`. If inference doesn't produce the schema you expect, define the schema explicitly with a `StructType` and pass it to `createDataFrame`, as shown in [Create a DataFrame with specified values](#create-dataframe-values).

For information on working with JSON and other semi-structured data on Databricks, see [Model semi-structured data](<../../06_Data_guides/semi_structured.md>).

#### Select a JSON field or object

To select a specific field or object from the converted JSON, use the `[]` notation. For example, to select the `products` field which itself is an array of products:

```python
display(df_drugs.select(df_drugs["products"]))
```

You can also chain together method calls to traverse multiple fields. For example, to output the brand name of the first product in a drug application:

```python
display(df_drugs.select(df_drugs["products"][0]["brand_name"]))
```

### Create a DataFrame from a file

To demonstrate creating a DataFrame from a file, this example loads CSV data in the `/databricks-datasets` directory.

To navigate to the sample datasets, you can use the [Databricks Utilties](<../../23_Developers/databricks_utils/_index.md>) file system commands. The following example uses `dbutils` to list the datasets available in `/databricks-datasets`:

```python
display(dbutils.fs.ls('/databricks-datasets'))
```

Alternatively, you can use `%fs` to access [Databricks CLI file system commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands), as shown in the following example:

```python
%fs ls '/databricks-datasets'
```

To create a DataFrame from a file or directory of files, specify the path in the `load` method:

```python
df_population = (spark.read
  .format("csv")
  .option("header", True)
  .option("inferSchema", True)
  .load("/databricks-datasets/samples/population-vs-price/data_geo.csv")
)
display(df_population)
```
