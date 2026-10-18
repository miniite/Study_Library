---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/datasources/03_Example_2_Write_to_a_custom_data_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark custom data sources - Example 2: Write to a custom data sink in a batch query

[← Example 1: Create a PySpark DataSource for batch query](<02_Example_1_Create_a_PySpark_DataSou.md>) · [Example 3: Create a PySpark GitHub DataSource using variants →](<04_Example_3_Create_a_PySpark_GitHub.md>) · section 3/7 of [PySpark custom data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about PySpark custom data sources on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To demonstrate PySpark DataSource writer capabilities, create a data source that writes each partition of a DataFrame to a file, then writes a summary marker file when the job commits.

### Step 1: Implement the writer for a batch query

First, implement the writer logic. Each executor calls `write()` once per partition. After all write tasks succeed, the driver calls `commit()`. If any task fails, the driver calls `abort()` instead.

```python
from dataclasses import dataclass
from pyspark.sql.datasource import DataSourceWriter, WriterCommitMessage

@dataclass
class SimpleCommitMessage(WriterCommitMessage):
    partition_id: int
    count: int

class FakeDataSourceWriter(DataSourceWriter):
    def __init__(self, options):
        self.path = options.get("path")
        assert self.path is not None

    def write(self, iterator):
        """
        Writes the rows in a partition to a file, then returns a commit message with the row count. Library imports must be within the method.
        """
        import json
        import os
        from pyspark import TaskContext

        # Runs on an executor, so create the output directory on the local node.
        os.makedirs(self.path, exist_ok=True)
        partition_id = TaskContext.get().partitionId()
        count = 0
        with open(os.path.join(self.path, f"part-{partition_id}.json"), "w") as file:
            for row in iterator:
                file.write(json.dumps(row.asDict()) + "\n")
                count += 1
        return SimpleCommitMessage(partition_id=partition_id, count=count)

    def commit(self, messages):
        """
        Runs on the driver after all write tasks succeed. Writes a summary of the write to a marker file.
        """
        import json
        import os

        # Runs on the driver, so create the output directory on the local node.
        os.makedirs(self.path, exist_ok=True)
        total_rows = sum(message.count for message in messages if message is not None)
        with open(os.path.join(self.path, "_SUCCESS"), "w") as file:
            file.write(json.dumps({"partitions": len(messages), "rows": total_rows}))

    def abort(self, messages):
        """
        Runs on the driver if any write task fails. Use it to clean up partial output.
        """
        import os

        # Runs on the driver, so create the output directory on the local node.
        os.makedirs(self.path, exist_ok=True)
        with open(os.path.join(self.path, "_FAILED"), "w") as file:
            file.write("write job aborted")
```

### Step 2: Define a writable DataSource

Next, define a `DataSource` subclass that implements `writer()`. The `overwrite` argument is `True` when the write mode is `overwrite` and `False` when it is `append`.

```python
from pyspark.sql.datasource import DataSource
from pyspark.sql.types import StructType

class FakeSinkDataSource(DataSource):
    """
    An example writable data source that saves rows to files.
    """

    @classmethod
    def name(cls):
        return "fakesink"

    def schema(self):
        return "name string, date string, zipcode string, state string"

    def writer(self, schema: StructType, overwrite: bool):
        return FakeDataSourceWriter(self.options)
```

### Step 3: Register and write to the data sink

To use the data source, register it. Then write a DataFrame to it by passing the short name to `format()` and an output directory to the `path` option. This example writes to a path in a Unity Catalog volume. Replace `<catalog>`, `<schema>`, and `<volume>` with an existing volume.

```python
spark.dataSource.register(FakeSinkDataSource)

output_path = "/Volumes/<catalog>/<schema>/<volume>/fakesink"

df = spark.range(3).selectExpr(
    "cast(id as string) as name",
    "'2025-01-01' as date",
    "'12345' as zipcode",
    "'California' as state",
)

df.write.format("fakesink").mode("append").option("path", output_path).save()
```

Note

The number of output files equals the number of partitions in the DataFrame, not the number of rows. The partition count comes from the cluster's default parallelism, so with more partitions than rows, some partitions receive no rows and produce empty files.
