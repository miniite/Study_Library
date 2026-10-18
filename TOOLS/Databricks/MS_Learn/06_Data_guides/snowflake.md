---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (OAuth)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using the Snowflake built-in OAuth integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to set up Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. To learn more about Lakehouse Federation, see [Connect to external databases and catalogs](<query_federation.md>)

To connect to your Snowflake database using Lakehouse Federation, you must create the following in your Azure Databricks Unity Catalog metastore (workspaces created after November 9, 2023 already have a Unity Catalog metastore provisioned automatically):

- A *connection* to your Snowflake database.
- A *foreign catalog* that mirrors your Snowflake database in Unity Catalog so that you can use Unity Catalog query syntax and data governance tools to manage Azure Databricks user access to the database.

This page covers how to run federated queries on Snowflake data using Snowflake's built-in OAuth integration. For other authentication methods, see the following pages:

- [OAuth with Microsoft Entra ID](<snowflake_entra/_index.md>)
- [OAuth with Okta](<snowflake_okta/_index.md>)
- [OAuth access token](<snowflake_oauth_access_token/_index.md>)
- [PEM private key](<snowflake_pem/_index.md>)
- [Basic authentication (username/password)](<snowflake_basic_auth/_index.md>)

You can run federated queries on Snowflake using query federation or catalog federation.

In query federation, JDBC pushes the Unity Catalog query down to the external database. This is ideal for on-demand reporting or proof-of-concept work on your ETL pipelines.

In catalog federation, the Unity Catalog query runs directly against file storage. This approach is helpful for incremental migration without code adaptation or as a longer-term hybrid model for organizations that must maintain some data in Snowflake alongside their data registered in Unity Catalog. See [Enable Snowflake catalog federation](<snowflake_catalog_federation/_index.md>).

## Query federation

### Requirements

Workspace requirements:

- Workspace enabled for Unity Catalog. Workspaces created after November 9, 2023 are enabled for Unity Catalog automatically, including automatic metastore provisioning. You don't need to create a metastore manually unless your workspace predates automatic enablement and hasn't been enabled for Unity Catalog. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).

Compute requirements:

- Network connectivity from your compute resource to the target database systems. See [Networking recommendations for Lakehouse Federation](<networking.md>).
- Azure Databricks compute must use Databricks Runtime 13.3 LTS or above and **Standard** or **Dedicated** access mode.
- SQL warehouses must be pro or serverless and must use 2023.40 or above.

Permissions required:

- To create a connection, you must be a metastore admin or a user with the `CREATE CONNECTION` privilege on the Unity Catalog metastore attached to the workspace. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CONNECTION` privilege by default.
- To create a foreign catalog, you must have the `CREATE CATALOG` permission on the metastore and be either the owner of the connection or have the `CREATE FOREIGN CATALOG` privilege on the connection. In workspaces that were enabled for Unity Catalog automatically, workspace admins have the `CREATE CATALOG` privilege by default.

Additional permission requirements are specified in each task-based section that follows.

### Create a security integration

In the Snowflake console, run `CREATE SECURITY INTEGRATION`. Replace the following values:

- `<integration-name>`: A unique name for your OAuth integration.
- `<workspace-url>`: A Azure Databricks workspace URL. You must set `OAUTH_REDIRECT_URI` to `https://<workspace-url>/login/oauth/snowflake.html`, where `<workspace-url>` is the unique URL of the Azure Databricks workspace where you will create the Snowflake connection.
- `<duration-in-seconds>`: A time length for refresh tokens.

  Important

  `OAUTH_REFRESH_TOKEN_VALIDITY` is a custom field that is set to 90 days by default. After the refresh token expires, you must re-authenticate the connection. Set the field to a reasonable time length.

For example:

```sql
CREATE SECURITY INTEGRATION <integration-name>
TYPE = oauth
ENABLED = true
OAUTH_CLIENT = custom
OAUTH_CLIENT_TYPE = 'CONFIDENTIAL'
OAUTH_REDIRECT_URI = 'https://<workspace-url>/login/oauth/snowflake.html'
OAUTH_ISSUE_REFRESH_TOKENS = TRUE
OAUTH_REFRESH_TOKEN_VALIDITY = <duration-in-seconds>
OAUTH_ENFORCE_PKCE = TRUE;
```

### Create a connection

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Snowflake**.
5. For **Auth type**, select `OAuth` from the drop-down menu.
6. (Optional) Add a comment.
7. Click **Next**.
8. Enter the following authentication and connection details for your Snowflake warehouse.

   - **Host**: For example, `snowflake-demo.east-us-2.azure.snowflakecomputing.com`
   - **Port**: For example, `443`
   - **User**: For example, `snowflake-user`
   - **Client ID**: In the Snowflake console, run `SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('<security-integration-name>')` to retrieve the client ID for the security integration.
   - **Client secret**: In the Snowflake console, run `SELECT SYSTEM$SHOW_OAUTH_CLIENT_SECRETS('<security-integration-name>')` to retrieve the client secret for the security integration.
   - **OAuth scope**: `refresh_token session:role:<role-name>`. Specify the Snowflake role to use in `<role-name>`.
   - **Sign in with Snowflake**: Click and sign in to Snowflake using your OAuth credentials.

     Upon successful sign-in, you are directed back to the **Set up connection** wizard.
9. Click **Create connection**.
10. On the **Catalog basics** page, enter a name for the foreign catalog. A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog.
11. (Optional) Click **Test connection** to confirm that it works.
12. Click **Create catalog**.
13. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
14. Change the **Owner** who will be able to manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
15. Grant **Privileges** on the catalog. Click **Grant**:

    1. Specify the **Principals** who will have access to objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
16. Click **Next**.
17. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<tags/_index.md>).
18. (Optional) Add a comment.
19. Click **Save**.

### Advanced connection options

Snowflake connections support the following advanced option for restricted-egress or private connectivity environments:

- `disableOCSPChecks`: Set to `true` to disable Online Certificate Status Protocol (OCSP) certificate revocation checks in the Snowflake JDBC driver.
  Disabling OCSP checks skips certificate revocation checking.

Important

Allow outbound traffic to the Snowflake OCSP responder whenever possible. Leave `disableOCSPChecks` unset or set it to `false`. Set it to `true` only if your restricted-egress or private connectivity setup cannot allow this traffic.

This option is not shown in Catalog Explorer. You can set it when you create the connection with SQL:

```sql
CREATE CONNECTION <connection-name> TYPE snowflake
OPTIONS (
  <connection-options>,
  disableOCSPChecks 'true'
);
```

For an existing connection, use [ALTER CONNECTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-connection).

### Case-sensitive database identifiers

The `database` field of the foreign catalog maps to a Snowflake database identifier. If the Snowflake database identifier is not case-sensitive, the casing you use in the foreign catalog `<database-name>` is preserved. However, if the Snowflake database identifier is case-sensitive, you must wrap the foreign catalog `<database-name>` in double quotes to preserve the case.

For example:

- `database` is converted to `DATABASE`
- `"database"` is converted to `database`
- `"database"""` is converted to `database"`

  To escape a double quote, use another double quote.
- `"database""` results in an error because the double quote is not escaped correctly.

For more information, see [Identifier requirements](https://docs.snowflake.com/sql-reference/identifiers-syntax) in the Snowflake documentation.

### Supported pushdowns

The following pushdowns are supported:

- Filters
- Projections
- Limit
- Offset
- Joins
- Aggregates (Average, Corr, CovPopulation, CovSample, Count, Max, Min, StddevPop, StddevSamp, Sum, VariancePop, VarianceSamp)
- Functions (String functions, Mathematical functions, Date, Time and Timestamp functions, and other miscellaneous functions, such as Alias, Cast, SortOrder)
- Window functions (DenseRank, Rank, RowNumber)
- Sorting
- Top-N (combining sort and limit into a single operation), supported in Databricks Runtime 17.3 and above

### Data type mappings

When you read from Snowflake to Spark, data types map as follows:

| Snowflake type | Spark type |
| --- | --- |
| `decimal`, `number`, `numeric` | `DecimalType` |
| `bigint`, `byteint`, `int`, `integer`, `smallint`, `tinyint` | `IntegerType` |
| `float`, `float4`, `float8` | `FloatType` |
| `double`, `double precision`, `real` | `DoubleType` |
| `char`, `character`, `string`, `text`, `time`, `varchar` | `StringType` |
| `binary` | `BinaryType` |
| `boolean` | `BooleanType` |
| `date` | `DateType` |
| `datetime`, `timestamp`, `timestamp_ltz`, `timestamp_ntz`, `timestamp_tz` | `TimestampType` |

### Networking considerations

Consider the following network requirements when you connect to Snowflake. For general Lakehouse Federation networking guidance, see [Networking recommendations for Lakehouse Federation](<networking.md>).

- If Azure Databricks compute cannot reach the Snowflake OCSP responder, connection attempts can fail during certificate validation. Databricks recommends allowing outbound traffic to the Snowflake OCSP responder.
  If your restricted-egress or private connectivity setup cannot allow that traffic, set the `disableOCSPChecks` Snowflake connection option to `true`. See [Advanced connection options](#advanced-connection-options).

- Snowflake supports Private Link egress as a [preview feature](https://docs.snowflake.com/LIMITEDACCESS/iceberg/tables-iceberg-configure-catalog-integration-rest-unity-private). Snowflake does not support [providing static IPs](https://community.snowflake.com/s/article/Does-snowflake-provide-static-list-IPs-of-Snowflake-instance-to-whitelist-into-split-tunneling-VPN), so you can't allowlist Snowflake IP addresses.

### Query federation limitations

- The Snowflake OAuth endpoint must be accessible from Azure Databricks control plane IPs. See [Outbound IPs from Azure Databricks control plane](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#outbound). Snowflake supports configuring network policies at the security integration level, which allows for a separate network policy that enables direct connectivity from the Azure Databricks control plane to the OAuth endpoint for authorization.
- **Use Proxy**, **Proxy host**, **Proxy port**, and Snowflake role configuration options are not supported. Specify **Snowflake role** as part of the OAuth scope.
- Foreign tables and views that contain columns with Snowflake-specific data types not supported by Unity Catalog, such as `VECTOR`, cannot be queried through Lakehouse Federation. Unity Catalog must store metadata for all columns in the foreign table, so unsupported column types cause an "Unsupported type" error even if the query does not reference those columns. To work around this, create a Snowflake view that excludes the unsupported columns and query the view instead.

## Additional resources

See the following articles in the Snowflake documentation:

- [Configure Snowflake OAuth for custom clients](https://docs.snowflake.com/en/user-guide/oauth-custom)
- [SQL reference: CREATE SECURITY INTEGRATION (Snowflake OAuth)](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake)
