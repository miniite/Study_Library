---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg/05_Use_Azure_Databricks_tables_with_P"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients - Use Azure Databricks tables with PyIceberg

[← Access Azure Databricks tables with Snowflake](<04_Access_Azure_Databricks_tables_wit.md>) · [REST API curl example →](<06_REST_API_curl_example.md>) · section 5/6 of [Access Azure Databricks tables from Apache Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use PyIceberg to access Azure Databricks tables, you must install PyIceberg with the required dependencies. PyIceberg requires `pyarrow` for table operations such as reading data and inspecting table metadata. Install PyIceberg with the `pyarrow` extra:

```bash
pip install "pyiceberg[pyarrow]"
```

Note

If you do not install `pyarrow`, operations such as describing or reading tables fail. For the full list of optional dependencies, see the [PyIceberg documentation](https://py.iceberg.apache.org/configuration/).

The following is an example of the configuration settings to allow PyIceberg to access Azure Databricks tables by connecting to the Iceberg REST Catalog in Unity Catalog:

```yaml
catalog:
  unity_catalog:
    uri: https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest
    warehouse: <uc-catalog-name>
    token: <token>
```

Replace the following variables:

- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). For example, `adb-1234567890123456.12.azuredatabricks.net`.

- `<uc-catalog-name>`: The name of the catalog in Unity Catalog that you need to access.
- `<token>`: A personal access token (PAT) for the principal configuring the integration.

See the [documentation for the PyIceberg REST catalog configuration](https://py.iceberg.apache.org/configuration/#rest-catalog).
