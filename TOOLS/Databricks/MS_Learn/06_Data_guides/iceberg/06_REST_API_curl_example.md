---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg/06_REST_API_curl_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients - REST API curl example

[← Use Azure Databricks tables with PyIceberg](<05_Use_Azure_Databricks_tables_with_P.md>) · [overview ↑](<_index.md>) · section 6/6 of [Access Azure Databricks tables from Apache Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following `curl` example loads a table using the REST API:

```bash
curl -X GET -H "Authorization: Bearer $OAUTH_TOKEN" -H "Accept: application/json" \
https://<workspace-instance>/api/2.1/unity-catalog/iceberg-rest/v1/catalogs/<uc_catalog_name>/namespaces/<uc_schema_name>/tables/<uc_table_name>
```

The response looks like this:

```
{
  "metadata-location": "abfss://my-container@my-storage-account.dfs.core.windows.net/path/to/iceberg/table/metadata/file",
  "metadata": <iceberg-table-metadata-json>,
  "config": {
    "expires-at-ms": "<epoch-ts-in-millis>",
    "adls.sas-token.<storage-account-name>.dfs.core.windows.net": "<temporary-sas-token>"
  }
}
```

Note

The `expires-at-ms` field indicates when the credentials expire. The default expiration time is one hour. For better performance, have the client cache the credentials until they expire before requesting new ones.

## Limitations

The following limitations apply when accessing managed Iceberg tables from external Iceberg clients:

- External Iceberg clients can't create managed Iceberg tables with the following data types: `UUID`, `Fixed(L)`, `TIME`, and nested `STRUCT` with required fields.
- External Iceberg clients can't run table maintenance operations, such as expiring snapshots and removing orphan files.
