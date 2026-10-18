---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/09_Securely_access_storage_credential"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Securely access storage credentials with secrets in a pipeline

[← Load data from a Python custom data source](<08_Load_data_from_a_Python_custom_dat.md>) · [overview ↑](<_index.md>) · section 9/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) to store credentials such as access keys or passwords. To configure the secret in your pipeline, use a Spark property in the pipeline settings cluster configuration. See [Configure classic compute for pipelines](<../configure_compute.md>).

The following example uses a secret to store an access key required to read input data from an Azure Data Lake Storage storage account using Auto Loader. You can use this same method to configure any secret required by your pipeline, for example, AWS keys to access S3, or the password to an Apache Hive metastore.

To learn more about working with Azure Data Lake Storage, see [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

Note

You must add the `spark.hadoop.` prefix to the `spark_conf` configuration key that sets the secret value.

```json
{
  "id": "43246596-a63f-11ec-b909-0242ac120002",
  "storage": "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/<path>",
  "clusters": [
    {
      "spark_conf": {
        "spark.hadoop.fs.azure.account.key.<storage-account-name>.dfs.core.windows.net": "{{secrets/<scope-name>/<secret-name>}}"
      },
      "autoscale": {
        "min_workers": 1,
        "max_workers": 5,
        "mode": "ENHANCED"
      }
    }
  ],
  "development": true,
  "continuous": false,
  "libraries": [
    {
      "notebook": {
        "path": "/Users/user@databricks.com/Pipeline Notebooks/pipeline quickstart"
      }
    }
  ],
  "name": "pipeline quickstart using ADLS2"
}
```

In this code sample, replace the following values.

| Placeholder | Replace with |
| --- | --- |
| `<container-name>` | The name of the Azure storage account container. |
| `<storage-account-name>` | The ADLS storage account name. |
| `<path>` | The path for pipeline output data and metadata. |
| `<scope-name>` | The Azure Databricks secret scope name. |
| `<secret-name>` | The name of the key containing the Azure storage account access key. |

```python
from pyspark import pipelines as dp

json_path = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/<path-to-input-dataset>"
@dp.create_table(
  comment="Data ingested from an ADLS2 storage account."
)
def read_from_ADLS2():
  return (
    spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "json")
      .load(json_path)
  )
```

In this code sample, replace the following values.

| Placeholder | Replace with |
| --- | --- |
| `<container-name>` | The name of the Azure storage account container that stores the input data. |
| `<storage-account-name>` | The ADLS storage account name. |
| `<path-to-input-dataset>` | The path to the input dataset. |
