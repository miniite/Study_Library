---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open/01_Prerequisites_Iceberg_clients_Read"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared with bearer tokens - Prerequisites + Iceberg clients: Read shared data

[← overview](<_index.md>) · [Apache Spark: Read shared data →](<02_Apache_Spark_Read_shared_data.md>) · section 1/5 of [Read data shared with bearer tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to read data that has been shared with you using the OpenSharing open sharing protocol, which uses a credential file (token-based security) for access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

A member of your team must download the credential file shared by the data provider and use a secure channel to share that file or file location with you. See [Get access in the Databricks-to-Open sharing model](<../recipient/_index.md>).

For connector-specific documentation, see [the download credentials page](https://oregon.cloud.databricks.com/delta-sharing/download-credentials).

Use external Iceberg clients, such as Snowflake, Trino, Flink, and Spark, to read shared data assets with zero-copy access using the [Apache Iceberg REST Catalog API](https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml).

### Obtain connection credentials

Before you access shared data assets with external Iceberg clients, gather the following credentials:

- The Iceberg REST Catalog endpoint
- A valid Bearer token
- The share name
- (Optional) The namespace or schema name
- (Optional) The table name

The Iceberg REST Catalog endpoint (`icebergEndpoint`) and Bearer token are found in the credential file shared with you by your data provider. For more information, see [Prerequisites](#prerequisites). The share name, namespace, and table name can be discovered programmatically using OpenSharing APIs.

Important

The `icebergEndpoint` is found in the credential file and has the format `<workspace-url>/api/2.0/delta-sharing/metastores/<metastore-id>/iceberg`.

The following examples show how to obtain the additional credentials. Enter the endpoint, Iceberg endpoint, and the Bearer token from the credential file where needed:

```shell
// List shares
curl -X GET "<endpoint>/shares" \
   -H "Authorization: Bearer <bearerToken>"

// List namespaces
curl -X GET "<icebergEndpoint>/v1/shares/<share>/namespaces" \
   -H "Authorization: Bearer <bearerToken>"

// List tables
curl -X GET "<icebergEndpoint>/v1/shares/<share>/namespaces/<namespace>/tables" \
   -H "Authorization: Bearer <bearerToken>"
```

Note

This method always retrieves the most up-to-date list of assets. However, it requires internet access and can be harder to integrate in no-code environments.

### Configure Iceberg catalog

After you obtain the necessary connection credentials, configure your client to use the Iceberg REST Catalog endpoints to create and query tables.

1. For each share, create a catalog integration.

   ```sql
   USE ROLE ACCOUNTADMIN;

   CREATE OR REPLACE CATALOG INTEGRATION <CATALOG_PLACEHOLDER>
   CATALOG_SOURCE = ICEBERG_REST
   TABLE_FORMAT = ICEBERG
   REST_CONFIG = (
      CATALOG_URI = '<icebergEndpoint>',
      WAREHOUSE = '<share_name>',
      ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS
   )
   REST_AUTHENTICATION = (
      TYPE = BEARER,
      BEARER_TOKEN = '<bearerToken>'
   )
   ENABLED = TRUE;
   ```
2. Optionally, add `REFRESH_INTERVAL_SECONDS` to keep metadata up to date. Set the value based on your catalog update frequency.

   ```sql
   REFRESH_INTERVAL_SECONDS = 30
   ```
3. After the catalog is configured, create a database from the catalog. This automatically creates all schemas and tables in that catalog.

   ```sql
   CREATE DATABASE <DATABASE_PLACEHOLDER>
   LINKED_CATALOG = (
      CATALOG = <CATALOG_PLACEHOLDER>
   );
   ```
4. To confirm that the sharing is successful, query from a table in the database. You should see the shared data from Azure Databricks.

If the result is empty or an error occurs, follow these common troubleshooting steps:

- Double-check the privileges, snapshot generation status, and REST credentials.
- Contact your data provider.
- See the documentation specific to your Iceberg client.

### Example: Access shared tables using different Iceberg clients

The following examples show how to access openshared tables using external Iceberg clients, such as Snowflake, Apache Spark, PyIceberg, and REST API, after obtaining your connection credentials. For more on obtaining connection credentials, see [Prerequisites](#prerequisites).

#### Snowflake

To read shared data assets in Snowflake, upload the credential file you downloaded and generate the necessary SQL command:

1. From your OpenSharing activation link, click the Snowflake icon.
2. On the Snowflake integration page, upload the credential file you received from the data provider.

   ![Upload credential file in Snowflake](<../../_media/upload_cred_snowflake_6e06f3_98a500.png>)
3. After loading the credential, choose the share you want to access in Snowflake.
4. Click **Generate SQL** after selecting the desired assets.

   ![Generate SQL command for Snowflake](<../../_media/sql_command_snowflake_d8f1ee_0f2c8e.png>)
5. Copy and paste the generated SQL into your Snowflake worksheet. Replace `CATALOG_PLACEHOLDER` with the name of the catalog you want to use and `DATABASE_PLACEHOLDER` with the name of the database you want to use.

**Limitations**

Connecting to the Iceberg REST Catalog in Snowflake has the following limitations:

- The metadata file doesn't automatically update with the latest snapshot. You must rely on auto-refresh or manual refreshes.
- R2 is not supported.
- All [Iceberg client limitations](#iceberg-client-limitations) apply.

#### Apache Spark

To access shared tables using Apache Spark, configure the Iceberg REST Catalog API with the following settings. Replace `<spark-catalog-name>` with a name for your catalog, and provide your connection credentials:

```ini
"spark.sql.extensions": "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions",

# Configuration for accessing tables shared using Delta Sharing
"spark.sql.catalog.<spark-catalog-name>":"org.apache.iceberg.spark.SparkCatalog",
"spark.sql.catalog.<spark-catalog-name>.type": "rest",
"spark.sql.catalog.<spark-catalog-name>.uri": "<icebergEndpoint>",
"spark.sql.catalog.<spark-catalog-name>.token": "<bearerToken>",
"spark.sql.catalog.<spark-catalog-name>.warehouse":"<share_name>",
"spark.sql.catalog.<spark-catalog-name>.scope":"all-apis"
```

#### PyIceberg

[PyIceberg](https://py.iceberg.apache.org/) is a Python implementation for accessing Iceberg tables without using a JVM. PyIceberg requires `pyarrow` for table operations such as reading data and inspecting table metadata. Install PyIceberg with the `pyarrow` extra:

```bash
pip install "pyiceberg[pyarrow]"
```

To access shared tables, add the following catalog configuration to your PyIceberg configuration file:

```yaml
catalog:
  delta_sharing:
    type: rest
    uri: <icebergEndpoint>
    warehouse: <share_name>
    token: <bearerToken>
```

#### REST API

Use a REST API call like the following `curl` example to load a table and retrieve its metadata along with temporary credentials for accessing the data files:

```bash
curl -X GET -H "Authorization: Bearer <bearerToken>" -H "Accept: application/json" \
<icebergEndpoint>/v1/shares/<share_name>/namespaces/<schema_name>/tables/<table_name>
```

The response includes the Iceberg table metadata, the S3 location, and temporary AWS credentials that allow your client to read the data files:

```json
{
  "metadata-location": "s3://bucket/path/to/iceberg/table/metadata/file",
  "metadata": { <iceberg-table-metadata-json> },
  "config": {
    "expires-at-ms": "<epoch-ts-in-millis>",
    "s3.access-key-id": "<temporary-s3-access-key-id>",
    "s3.session-token": "<temporary-s3-session-token>",
    "s3.secret-access-key": "<temporary-secret-access-key>",
    "client.region": "<aws-bucket-region-for-metadata-location>"
  }
}
```

### Iceberg client limitations

The following limitations apply when querying OpenSharing data from Iceberg clients:

- When listing tables in a namespace, if the namespace contains more than 100 shared views, the response is limited to the first 100 views.
