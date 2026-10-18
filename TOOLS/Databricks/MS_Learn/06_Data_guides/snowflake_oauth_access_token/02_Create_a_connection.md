---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_oauth_access_token/02_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-oauth-access-token"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (OAuth access token) - Create a connection

[← Requirements](<01_Requirements.md>) · [Case-sensitive database identifiers →](<03_Case_sensitive_database_identifier.md>) · section 2/3 of [Run federated queries on Snowflake (OAuth access token)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using an OAuth access token.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-oauth-access-token](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-oauth-access-token); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click ![Plug icon.](<../../_media/plugicon_2bad2d_2dd789.svg>) **Connect**, then click **Connections**.
3. Click the **Create connection** button.
4. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
5. For **Connection type**, select **Snowflake**.
6. For **Auth type**, select `OAuth Access Token` from the drop-down menu.
7. (Optional) Add a comment.
8. Click **Next**.
9. Enter the following authentication and connection details on the **Authentication** page.

   - **Host**: For example, `snowflake-demo.east-us-2.azure.snowflakecomputing.com`.
   - **Port**: The default value is `443`.
   - **User**: Use your personal Snowflake username.
   - **Access token**: Access token from [Request an OAuth access token](#request-an-oauth-access-token).
   - (Optional) **Expires in secs**: The expiration time (in seconds) for the access token from [Request an OAuth access token](#request-an-oauth-access-token) (`expires_in`).
10. Click **Next**.
11. On the **Connection details** page, enter the name of your **Snowflake warehouse**.
12. If you want to use proxy for connecting to Snowflake, check the **Use proxy** box and fill in the required details.
13. Click **Create connection**.
14. On the **Catalog basics** page, enter a name for the foreign catalog.
15. For **Database**, enter a database name in Snowflake. A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog.
16. (Optional) Click **Test connection** to confirm that it works.
17. Click **Create catalog**.
18. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
19. Change the **Owner** who will be able to manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
20. Grant **Privileges** on the catalog. Click **Grant**:

    1. Specify the **Principals** who will have access to objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
21. Click **Next**.
22. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
23. (Optional) Add a comment.
24. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
CREATE CONNECTION <connection-name> TYPE snowflake
OPTIONS (
  host '<hostname>',
  port '<port>',
  sfWarehouse '<warehouse-name>',
  user '<user>',
  access_token '<access-token>',
  expires_in_secs '<expiration-time-in-seconds>'
);
```

Databricks recommends using [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE snowflake
OPTIONS (
  host '<hostname>',
  port '<port>',
  sfWarehouse '<warehouse-name>',
  user secret ('<secret-scope>','<secret-key-user>'),
  access_token secret ('<secret-scope>','<secret-key-access-token>'),
  expires_in_secs '<expiration-time-in-seconds>'
)
```

For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).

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
