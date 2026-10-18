---
id: "TOOLS/Databricks/MS_Learn/23_Developers/volumes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/volumes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage files in Unity Catalog volumes with the Databricks ODBC Driver

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/volumes)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to upload, download, and delete files in Unity Catalog volumes using the Databricks ODBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/volumes](https://learn.microsoft.com/en-us/azure/databricks/integrations/odbc/volumes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to upload, download, and delete files in Unity Catalog [volumes](<../06_Data_guides/volumes/_index.md>) using the [Databricks ODBC Driver](<odbc.md>).

## Requirements

- Databricks ODBC Driver version 2.8.2 or above
- Native query mode enabled (default). If disabled, add `UseNativeQuery=1` or `UseNativeQuery=2` to your connection string.

For a complete Python example with authentication setup, see [Connect Python and pyodbc to Azure Databricks](<pyodbc/_index.md>).

## Upload a file

To upload a file, add the `StagingAllowedLocalPaths` property to your connection string with the path of the file to upload. For multiple source locations, use a comma-separated list (for example, `/tmp/,/usr/tmp/`).

Important

In multi-tenant environments where users control the ODBC URL (such as BI tools or developer services), set `StagingAllowedLocalPaths` to a sandbox location or non-existent path. This prevents users from writing arbitrary files and interfering with the service's internal deployment.

To overwrite an existing file, add `OVERWRITE` to the statement.

```python
conn_string = "".join([
    "DRIVER=", os.getenv("ODBC_DRIVER", "/Library/simba/spark/lib/libsparkodbc_sbu.dylib"),
    ";Host=", os.getenv("ODBC_HOST_NAME", "<<HOST_NAME>>"),
    ";PORT=443",
    ";HTTPPath=", os.getenv("ODBC_HTTP_PATH", "/sql/1.0/endpoints/1234567890"),
    ";AuthMech=11",
    ";SSL=1",
    ";ThriftTransport=2",
    ";SparkServerType=3",
    ";Auth_Flow=0",
    ";Auth_AccessToken=", os.getenv("API_TOKEN", "<<NO_ACCESS_TOKEN_IS_SET>>"),
    ";StagingAllowedLocalPaths=", "/tmp"),
    os.getenv("ODBC_OPTIONS", ""),
])

conn = pyodbc.connect(conn_string, autocommit=True)
cursor = conn.cursor()
cursor.execute("PUT '" +
    "/tmp/my-data.csv" +
    "' INTO '" +
    "/Volumes/main/default/my-volume/my-data.csv" +
    "' OVERWRITE")
```

## Download a file

Use `GET` to download a file from a volume to a local path:

```python
conn = pyodbc.connect(conn_string, autocommit=True)
cursor = conn.cursor()
cursor.execute("GET '" +
    "/Volumes/main/default/my-volume/my-data.csv" +
    "' TO '" +
    "/tmp/my-downloaded-data.csv" +
    "'")
```

## Delete a file

Use `REMOVE` to delete a file from a volume:

```python
conn = pyodbc.connect(conn_string, autocommit=True)
cursor = conn.cursor()
cursor.execute("REMOVE '" +
    "/Volumes/main/default/my-volume/my-data.csv" +
    "'")
```
