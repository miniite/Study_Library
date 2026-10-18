---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/datasources/02_Example_1_Create_a_PySpark_DataSou"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark custom data sources - Example 1: Create a PySpark DataSource for batch query

[← DataSource class](<01_DataSource_class.md>) · [Example 2: Write to a custom data sink in a batch query →](<03_Example_2_Write_to_a_custom_data_s.md>) · section 2/7 of [PySpark custom data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about PySpark custom data sources on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To demonstrate PySpark DataSource reader capabilities, create a data source that generates example data using the `faker` Python package. For more information about `faker`, see the [Faker documentation](https://faker.readthedocs.io/en/master/).

Install the `faker` package using the following command:

```python
%pip install faker
```

### Step 1: Implement the reader for a batch query

First, implement the reader logic to generate example data. Use the installed `faker` library to populate each field in the schema.

```python
class FakeDataSourceReader(DataSourceReader):

    def __init__(self, schema, options):
        self.schema: StructType = schema
        self.options = options

    def read(self, partition):
        # Library imports must be within the method.
        from faker import Faker
        fake = Faker()

        # Every value in this `self.options` dictionary is a string.
        num_rows = int(self.options.get("numRows", 3))
        for _ in range(num_rows):
            row = []
            for field in self.schema.fields:
                value = getattr(fake, field.name)()
                row.append(value)
            yield tuple(row)
```

### Step 2: Define the example DataSource

Next, define your new PySpark DataSource as a subclass of `DataSource` with a name, schema, and reader. The `reader()` method must be defined to read from a data source in a batch query.

```python
from pyspark.sql.datasource import DataSource, DataSourceReader
from pyspark.sql.types import StructType

class FakeDataSource(DataSource):
    """
    An example data source for batch query using the `faker` library.
    """

    @classmethod
    def name(cls):
        return "fake"

    def schema(self):
        return "name string, date string, zipcode string, state string"

    def reader(self, schema: StructType):
        return FakeDataSourceReader(schema, self.options)
```

### Step 3: Register and use the example data source

To use the data source, register it. By default, the `FakeDataSource` has three rows, and the schema includes these `string` fields: `name`, `date`, `zipcode`, `state`. The following example registers, loads, and outputs the example data source with the defaults:

```python
spark.dataSource.register(FakeDataSource)
spark.read.format("fake").load().show()
```

```output
+-----------------+----------+-------+----------+
|             name|      date|zipcode|     state|
+-----------------+----------+-------+----------+
|Christine Sampson|1979-04-24|  79766|  Colorado|
|       Shelby Cox|2011-08-05|  24596|   Florida|
|  Amanda Robinson|2019-01-06|  57395|Washington|
+-----------------+----------+-------+----------+
```

Only `string` fields are supported, but you can specify a schema with any fields that correspond to `faker` package providers' fields to generate random data for testing and development. The following example loads the data source with `name` and `company` fields:

```python
spark.read.format("fake").schema("name string, company string").load().show()
```

```output
+---------------------+--------------+
|name                 |company       |
+---------------------+--------------+
|Tanner Brennan       |Adams Group   |
|Leslie Maxwell       |Santiago Group|
|Mrs. Jacqueline Brown|Maynard Inc   |
+---------------------+--------------+
```

To load the data source with a custom number of rows, specify the `numRows` option. The following example specifies 5 rows:

```python
spark.read.format("fake").option("numRows", 5).load().show()
```

```output
+--------------+----------+-------+------------+
|          name|      date|zipcode|       state|
+--------------+----------+-------+------------+
|  Pam Mitchell|1988-10-20|  23788|   Tennessee|
|Melissa Turner|1996-06-14|  30851|      Nevada|
|  Brian Ramsey|2021-08-21|  55277|  Washington|
|  Caitlin Reed|1983-06-22|  89813|Pennsylvania|
| Douglas James|2007-01-18|  46226|     Alabama|
+--------------+----------+-------+------------+
```
