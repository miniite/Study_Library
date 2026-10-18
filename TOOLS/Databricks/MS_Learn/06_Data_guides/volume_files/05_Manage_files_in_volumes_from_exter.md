---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files/05_Manage_files_in_volumes_from_exter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes - Manage files in volumes from external tools

[← List and query files in volumes with SQL](<04_List_and_query_files_in_volumes_wi.md>) · [Limitations of working with files in volumes →](<06_Limitations_of_working_with_files.md>) · section 5/6 of [Work with files in Unity Catalog volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides a suite of tools for programmatically managing files in volumes from your local environment or integrated systems.

### SQL commands for files in volumes

Azure Databricks supports the following SQL keywords for interacting with files in volumes:

- [PUT INTO](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-connector-put-into)
- [GET](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-connector-get)
- [REMOVE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-connector-remove)
- [LIST](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-list)

In Azure Databricks notebooks and the SQL query editor, only the `LIST` command is supported. The other SQL commands (`PUT INTO`, `GET`, and `REMOVE`) are available through the following Databricks SQL connectors and drivers, which support managing files in volumes:

- [Databricks SQL Connector for Python](<../../23_Developers/python_sql_connector/_index.md>)
- [Databricks SQL Driver for Go](<../../23_Developers/go_sql_driver/_index.md>)
- [Databricks SQL Driver for Node.js](<../../23_Developers/nodejs_sql_driver/_index.md>)
- [Databricks JDBC driver](<../../23_Developers/volumes_496b69.md>)
- [Databricks ODBC driver](<../../23_Developers/volumes.md>)

### Manage files in volumes with the Databricks CLI

Use the subcommands in `databricks fs`. See [`fs` command group](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/fs-commands).

Note

The Databricks CLI requires the scheme `dbfs:/` to precede all volumes paths. For example, `dbfs:/Volumes/catalog_name/schema_name/volume_name/path/to/data`.

### Manage files in volumes with SDKs

The following SDKs support managing files in volumes:

- The Databricks SDK for Python. Use the available methods in [WorkspaceClient.files](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/files/files.html#databricks.sdk.service.files.FilesAPI). For examples, see [Manage files in Unity Catalog volumes](<../../23_Developers/sdk_python/_index.md>).
- The Databricks SDK for Java. Use the available methods in [WorkspaceClient.files](https://javadoc.io/static/com.databricks/databricks-sdk-java/0.25.0/com/databricks/sdk/service/files/FilesAPI.html). For examples, see [Manage files in Unity Catalog volumes](<../../23_Developers/sdk_java/_index.md>).
- The Databricks SDK for Go. Use the available methods in [WorkspaceClient.files](https://pkg.go.dev/github.com/databricks/databricks-sdk-go@v0.40.1/service/files#FilesInterface). For examples, see [Manage files in Unity Catalog volumes](<../../23_Developers/sdk_go/_index.md>).

### Manage files in volumes with the REST API

Use the [Files API](https://docs.databricks.com/api/workspace/files) to manage files in volumes.

#### REST API examples for files in volumes

The following examples use `curl` and the Databricks REST API to perform file management tasks in volumes.

The following example creates an empty folder named `my-folder` in the specified volume.

```bash
curl --request PUT "https://${DATABRICKS_HOST}/api/2.0/fs/directories/Volumes/main/default/my-volume/my-folder/" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

The following example creates a file named `data.csv` with the specified data in the specified path in the volume.

```bash
curl --request PUT "https://${DATABRICKS_HOST}/api/2.0/fs/files/Volumes/main/default/my-volume/my-folder/data.csv?overwrite=true" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}" \
--header "Content-Type: application/octet-stream" \
--data-binary $'id,Text\n1,Hello World!'
```

The following example lists the contents of a volume in the specified path. This example uses [jq](https://jqlang.github.io/jq/) to format the response body's JSON for easier reading.

```bash
curl --request GET "https://${DATABRICKS_HOST}/api/2.0/fs/directories/Volumes/main/default/my-volume/" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq .
```

The following example lists the contents of a folder in a volume in the specified path. This example uses [jq](https://jqlang.github.io/jq/) to format the response body's JSON for easier reading.

```bash
curl --request GET "https://${DATABRICKS_HOST}/api/2.0/fs/directories/Volumes/main/default/my-volume/my-folder" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq .
```

The following example prints the contents of a file in the specified path in a volume.

```bash
curl --request GET "https://${DATABRICKS_HOST}/api/2.0/fs/files/Volumes/main/default/my-volume/my-folder/data.csv" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

The following example deletes a file in the specified path from a volume.

```bash
curl --request DELETE "https://${DATABRICKS_HOST}/api/2.0/fs/files/Volumes/main/default/my-volume/my-folder/data.csv" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}"
```

The following example deletes a folder from the specified volume.

```bash
curl --request DELETE "https://${DATABRICKS_HOST}/api/2.0/fs/directories/Volumes/main/default/my-volume/my-folder/" \
--header "Authorization: Bearer ${DATABRICKS_TOKEN}"
```
