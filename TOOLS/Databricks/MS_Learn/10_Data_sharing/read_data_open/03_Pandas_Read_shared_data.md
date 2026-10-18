---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open/03_Pandas_Read_shared_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared with bearer tokens - Pandas: Read shared data

[← Apache Spark: Read shared data](<02_Apache_Spark_Read_shared_data.md>) · [Power BI: Read shared data →](<04_Power_BI_Read_shared_data.md>) · section 3/5 of [Read data shared with bearer tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to read data that has been shared with you using the OpenSharing open sharing protocol, which uses a credential file (token-based security) for access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to access shared data in `pandas` 0.25.3 or above.

These instructions assume that you have access to the credential file that was shared by the data provider. See [Get access in the Databricks-to-Open sharing model](<../recipient/_index.md>).

Note

If you are using `pandas` on a Azure Databricks workspace that is enabled for Unity Catalog, and you used the import provider UI to import the provider and share, the instructions in this section do not apply to you. You can access shared tables just as you would any other table that is registered in Unity Catalog. You do not need to install the `delta-sharing` Python connector or provide the path to the credential file. See [Import a provider and read shared data in Azure Databricks](<../read_data_open_databricks/_index.md>).

### Install the OpenSharing Python connector

To access metadata related to the shared data, such as the list of tables shared with you, you must install the [delta-sharing Python connector](https://delta.io/connectors/). For information about Python connector limitations, see  [OpenSharing Python connector limitations](#python-limitations).

```bash
pip install delta-sharing
```

### List shared tables using `pandas`

To list the tables in the share, run the following, replacing `<profile-path>/config.share` with the location of the credential file.

```python
import delta_sharing

client = delta_sharing.SharingClient(f"<profile-path>/config.share")

client.list_all_tables()
```

If the output is empty or doesn't contain the tables you expect, contact the data provider.

### Access shared data using `pandas`

To access shared data in `pandas` using Python, run the following, replacing the variables as follows:

- `<profile-path>`: the location of the credential file.
- `<share-name>`: the value of `share=` for the table.
- `<schema-name>`: the value of `schema=` for the table.
- `<table-name>`: the value of `name=` for the table.

```python
import delta_sharing
delta_sharing.load_as_pandas(f"<profile-path>#<share-name>.<schema-name>.<table-name>")
```

### Access a shared change data feed using `pandas`

To access the change data feed for a shared table in `pandas` using Python run the following, replacing the variables as follows. A change data feed may not be available, depending on whether or not the data provider shared the change data feed for the table.

- `<starting-version>`: optional. The starting version of the query, inclusive.
- `<ending-version>`: optional. The ending version of the query, inclusive.
- `<starting-timestamp>`: optional. The starting timestamp of the query. This is converted to a version created greater or equal to this timestamp.
- `<ending-timestamp>`: optional. The ending timestamp of the query. This is converted to a version created earlier or equal to this timestamp.

```python
import delta_sharing
delta_sharing.load_table_changes_as_pandas(
  f"<profile-path>#<share-name>.<schema-name>.<table-name>",
  starting_version=<starting-version>,
  ending_version=<ending-version>)

delta_sharing.load_table_changes_as_pandas(
  f"<profile-path>#<share-name>.<schema-name>.<table-name>",
  starting_timestamp=<starting-timestamp>,
  ending_timestamp=<ending-timestamp>)
```

If the output is empty or doesn't contain the data you expect, contact the data provider.
