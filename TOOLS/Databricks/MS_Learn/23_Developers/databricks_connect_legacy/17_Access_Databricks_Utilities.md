---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/17_Access_Databricks_Utilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Access Databricks Utilities

[← Work with dependencies](<16_Work_with_dependencies.md>) · [Troubleshooting →](<18_Troubleshooting.md>) · section 17/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to use Databricks Connect to access [Databricks Utilities](<../databricks_utils/_index.md>).

You can use `dbutils.fs` and `dbutils.secrets` utilities of the [Databricks Utilities (`dbutils`) reference](<../databricks_utils/_index.md>) module.
Supported commands are `dbutils.fs.cp`, `dbutils.fs.head`, `dbutils.fs.ls`, `dbutils.fs.mkdirs`, `dbutils.fs.mv`, `dbutils.fs.put`, `dbutils.fs.rm`, `dbutils.secrets.get`, `dbutils.secrets.getBytes`, `dbutils.secrets.list`, `dbutils.secrets.listScopes`.
See [File system utility (dbutils.fs)](<../databricks_utils/_index.md>) or run `dbutils.fs.help()` and [Secrets utility (dbutils.secrets)](<../databricks_utils/_index.md>) or run `dbutils.secrets.help()`.

### Python

```python
from pyspark.sql import SparkSession
from pyspark.dbutils import DBUtils

spark = SparkSession.builder.getOrCreate()

dbutils = DBUtils(spark)
print(dbutils.fs.ls("dbfs:/"))
print(dbutils.secrets.listScopes())
```

When using Databricks Runtime 7.3 LTS or above, to access the DBUtils module in a way that works both locally and in Azure Databricks clusters, use the following `get_dbutils()`:

```python
def get_dbutils(spark):
  from pyspark.dbutils import DBUtils
  return DBUtils(spark)
```

Otherwise, use the following `get_dbutils()`:

```python
def get_dbutils(spark):
  if spark.conf.get("spark.databricks.service.client.enabled") == "true":
    from pyspark.dbutils import DBUtils
    return DBUtils(spark)
  else:
    import IPython
    return IPython.get_ipython().user_ns["dbutils"]
```

### Scala

```scala
val dbutils = com.databricks.service.DBUtils
println(dbutils.fs.ls("dbfs:/"))
println(dbutils.secrets.listScopes())
```

### Copying files between local and remote filesystems

You can use `dbutils.fs` to copy files between your client and remote filesystems. Scheme `file:/` refers to the local filesystem on the client.

```python
from pyspark.dbutils import DBUtils
dbutils = DBUtils(spark)

dbutils.fs.cp('file:/home/user/data.csv', 'dbfs:/uploads')
dbutils.fs.cp('dbfs:/output/results.csv', 'file:/home/user/downloads/')
```

The maximum file size that can be transferred that way is 250 MB.

### Enable `dbutils.secrets.get`

Because of security restrictions, the ability to call `dbutils.secrets.get` is disabled by default. Contact Azure Databricks support to enable this feature for your workspace.

## Set Hadoop configurations

On the client you can set Hadoop configurations using the `spark.conf.set` API, which applies to SQL and DataFrame operations. Hadoop configurations set on the `sparkContext` must be set in the cluster configuration or using a notebook. This is because configurations set on `sparkContext` are not tied to user sessions but apply to the entire cluster.
