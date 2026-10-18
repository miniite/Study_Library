---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg/04_Access_Azure_Databricks_tables_wit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients - Access Azure Databricks tables with Snowflake

[← Use Iceberg tables with Apache Spark](<03_Use_Iceberg_tables_with_Apache_Spa.md>) · [Use Azure Databricks tables with PyIceberg →](<05_Use_Azure_Databricks_tables_with_P.md>) · section 4/6 of [Access Azure Databricks tables from Apache Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Snowflake provides two options for accessing tables through the Iceberg REST catalog: using Snowflake's catalog-linked databases, or using external tables.

For both options, first configure a Snowflake catalog integration. Azure Databricks supports the following authentication methods for Snowflake catalog integrations:

- **Bearer token**: Uses a Azure Databricks personal access token (PAT) or OAuth token. Supported on all clouds.
- **Entra service principal OAuth (Azure only)**: Uses a Microsoft Entra ID service principal to authenticate directly against the Entra token endpoint.

For more details on Snowflake authentication options for REST catalog integrations, see the [Snowflake documentation](https://docs.snowflake.com/en/sql-reference/sql/create-catalog-integration-rest).

### Snowflake with bearer token authentication

The following example configures a Snowflake catalog integration using a bearer token. You can use a Azure Databricks personal access token (PAT) or an OAuth token generated from a Azure Databricks service principal. For details on generating OAuth tokens, see [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

```sql
CREATE OR REPLACE CATALOG INTEGRATION <catalog-integration-name>
  CATALOG_SOURCE = ICEBERG_REST
  TABLE_FORMAT = ICEBERG
  CATALOG_NAMESPACE = '<uc-schema-name>'
  REST_CONFIG = (
    CATALOG_URI = '<workspace-url>/api/2.1/unity-catalog/iceberg-rest',
    WAREHOUSE = '<uc-catalog-name>'
  )
  REST_AUTHENTICATION = (
    TYPE = BEARER
    BEARER_TOKEN = '<token>'
  )
  ENABLED = TRUE;
```

Replace the following variables:

- `<catalog-integration-name>`: The name you want to assign the catalog registered to Snowflake.
- `<uc-schema-name>`: The name of the schema in Unity Catalog that you need to access.
- `<uc-catalog-name>`: The name of the catalog in Unity Catalog that you need to access.
- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). For example, `https://cust-success.cloud.databricks.com` or `https://adb-1234567890123456.12.azuredatabricks.net`.
- `<token>`: A personal access token (PAT) for the principal configuring the integration.

### Snowflake with Entra service principal OAuth

On Azure, Snowflake catalog integrations that use an Entra-backed service principal cannot use the Azure Databricks OIDC token endpoint (`<workspace-url>/oidc/v1/token`). Instead, you must authenticate directly against the Microsoft Entra token endpoint. This is different from the OAuth approach used for other Iceberg clients (such as Apache Spark) on Azure.

Note

Snowflake's documentation may indicate that Entra ID is not supported. The configuration below uses Entra OAuth targeting the Azure Databricks resource scope and is the supported path for reading Unity Catalog from Snowflake on Azure.

Before you begin, make sure you have:

- An Entra service principal with the `EXTERNAL USE SCHEMA` privilege granted on the target schema in Unity Catalog. See [Grant a principal Unity Catalog privileges](<../admin.md#external-schema>).
- The service principal's client ID and client secret.
- Your Azure tenant ID.

Run the following SQL in Snowflake:

```sql
CREATE OR REPLACE CATALOG INTEGRATION <catalog-integration-name>
  CATALOG_SOURCE = ICEBERG_REST
  TABLE_FORMAT = ICEBERG
  CATALOG_NAMESPACE = '<uc-schema-name>'
  REST_CONFIG = (
    CATALOG_URI = 'https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest'
    WAREHOUSE = '<uc-catalog-name>'
  )
  REST_AUTHENTICATION = (
    TYPE = OAUTH
    OAUTH_TOKEN_URI = 'https://login.microsoftonline.com/<azure-tenant-id>/oauth2/v2.0/token'
    OAUTH_CLIENT_ID = '<entra-client-id>'
    OAUTH_CLIENT_SECRET = '<entra-client-secret>'
    OAUTH_ALLOWED_SCOPES = ('2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default')
  )
  ENABLED = TRUE
  REFRESH_INTERVAL_SECONDS = 600;
```

Replace the following variables:

- `<catalog-integration-name>`: The name you want to assign the catalog registered to Snowflake.
- `<uc-schema-name>`: The name of the schema in Unity Catalog you need to access.
- `<uc-catalog-name>`: The name of the catalog in Unity Catalog you need to access.
- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). For example, `adb-1234567890123456.12.azuredatabricks.net`.
- `<azure-tenant-id>`: Your Microsoft Entra tenant ID.
- `<entra-client-id>`: The application (client) ID of the Entra service principal.
- `<entra-client-secret>`: A client secret for the Entra service principal.

Important

The scope `2ff814a6-3304-4ab8-85cb-cd0e6f879c1d/.default` is the Azure Databricks application ID registered in Entra. This is distinct from the `all-apis` scope used with the Azure Databricks OIDC endpoint. Using the wrong scope is a common cause of authentication failures when configuring this integration.

After creating the catalog integration, follow the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/tables-iceberg-catalog-linked-database) to create a catalog-linked database to access your tables.

For more information on creating and managing Entra service principals for Azure Databricks, see [Authenticate with Microsoft Entra service principals](<../../23_Developers/azure_sp/_index.md>).

Note

Snowflake does not support Entra authentication for catalog integrations that use private networking (Azure Private Link) to connect to Azure Databricks. The connection to the Azure Databricks Iceberg REST catalog endpoint must use public networking when authenticating with an Entra service principal.

### Catalog-linked databases

Snowflake's [catalog-linked databases](https://docs.snowflake.com/en/user-guide/tables-iceberg-catalog-linked-database) automatically sync with Unity Catalog to detect schemas and Iceberg tables. This eliminates the need for manual metadata refresh.

After configuring a Snowflake catalog integration, refer to the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/tables-iceberg-catalog-linked-database) to create a catalog-linked database to access your tables.

Important

Attempting to write from Snowflake to read-only Azure Databricks tables can result in errors. Refer to the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/tables-iceberg-externally-managed-writes) for supported operations.

### External tables

Alternatively, you can create external tables after creating a Snowflake catalog integration. This approach requires manually refreshing metadata to see updates.

```sql
CREATE OR REPLACE ICEBERG TABLE my_table
  CATALOG = '<catalog-integration-name>'
  CATALOG_TABLE_NAME = '<uc-table-name>';
```
