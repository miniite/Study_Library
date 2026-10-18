---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_okta/05_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (Okta) - Create a connection

[← Create a security integration](<04_Create_a_security_integration.md>) · [Case-sensitive database identifiers →](<06_Case_sensitive_database_identifier.md>) · section 5/6 of [Run federated queries on Snowflake (Okta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to run federated queries on Snowflake data not managed by Azure Databricks using Okta as the external OAuth provider.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-okta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### U2M flow

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Snowflake**.
5. For **Auth type**, select `OAuth` from the drop-down menu.
6. (Optional) Add a comment.
7. Click **Next**.
8. Enter the following authentication and connection details for your Snowflake warehouse:

   - **Host**: For example, `snowflake-demo.east-us-2.azure.snowflakecomputing.com`
   - **Port**: For example, `443`
   - **User**: For example, `snowflake-user`
   - **Authorization endpoint**: `https://<OKTA_ENV_ID>.okta.com/oauth2/<AUTH_SERVER_ID>/v1/authorize`
   - **Client secret**: The client secret that you saved when you created the security integration.
   - **Client ID**: The client ID that you saved when you created the security integration.
   - **OAuth scope**: `session:role:PUBLIC offline_access`
   - **OAuth provider**: `Okta`
   - **Sign in with Okta**: Click and sign in to Snowflake using your Okta credentials.
9. Click **Next**.
10. Enter the following **connection details** for your connection:

    - **Snowflake warehouse**: The name of the warehouse you want to use.
    - (Optional) **Use proxy**: Whether to connect to Snowflake using a proxy server.
    - (Optional) **Proxy host**: Host of the proxy used to connect to Snowflake. You must also select **Use proxy** and specify **Proxy port**.
    - (Optional) **Proxy port**: Port of the proxy used to connect to Snowflake. You must also select **Use proxy** and specify **Proxy host**.
    - (Optional) **Snowflake role**: The default security role to use for the session after connecting.
11. Click **Create connection**.
12. On the **Catalog basics** page, enter a name for the foreign catalog.
13. (Optional) Click **Test connection** to confirm that it works.
14. Click **Create catalog**.
15. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access** or click **Assign to workspaces**, select the workspaces, then click **Assign**.
16. Change the **Owner** who can manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
17. Grant **Privileges** on the catalog. Click **Grant**:

    1. Specify the **Principals** who can access objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
18. Click **Next**.
19. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
20. (Optional) Add a comment.
21. Click **Save**.

### M2M flow : Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Snowflake**.
5. For **Auth type**, select `OAuth Machine to Machine` from the drop-down menu.
6. (Optional) Add a comment.
7. Click **Next**.
8. Enter the following authentication details for your connection:

   - **Host**: For example, `snowflake-demo.east-us-2.azure.snowflakecomputing.com`
   - **Port**: For example, `443`
   - **Openid metadata endpoint**: `https://<OKTA_ENV_ID>.okta.com/oauth2/<AUTH_SERVER_ID>/.well-known/oauth-authorization-server`
   - **Client secret**: The client secret that you saved when you created the security integration.
   - **Client ID**: The client ID that you saved when you created the security integration.
   - **OAuth scope**: `session:role:PUBLIC`
9. Click **Next**.
10. Enter the following connection details for your connection:

    - **Snowflake warehouse**: The name of the warehouse you want to use.
    - (Optional) **Proxy host**: Host of the proxy used to connect to Snowflake. You must also select **Use proxy** and specify **Proxy port**.
    - (Optional) **Use proxy**: Whether to connect to Snowflake using a proxy server.
    - (Optional) **Proxy port**: Port of the proxy used to connect to Snowflake. You must also select **Use proxy** and specify **Proxy host**.
    - (Optional) **Snowflake role**: The default security role to use for the session after connecting.
11. Click **Create connection**.
12. On the **Catalog basics** page, enter a name for the foreign catalog.
13. (Optional) Click **Test connection** to confirm that it works.
14. Click **Create catalog**.
15. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access** or click **Assign to workspaces**, select the workspaces, then click **Assign**.
16. Change the **Owner** who can manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
17. Grant **Privileges** on the catalog. Click **Grant**:

    1. Specify the **Principals** who can access objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
18. Click **Next**.
19. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
20. (Optional) Add a comment.
21. Click **Save**.

### M2M flow : SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
CREATE CONNECTION <connection-name>
TYPE SNOWFLAKE
OPTIONS (
  host '<hostname>',
  port '443',
  sfWarehouse '<warehouse-name>',
  client_id '<client-id>',
  client_secret '<client-secret>',
  openid_metadata_endpoint '<oidc-metadata-endpoint>',
  oauth_scope 'session:role:PUBLIC'
);
```

You can then create a foreign catalog using the new connection by running the following command:

```sql
CREATE FOREIGN CATALOG <catalog-name>
USING CONNECTION <connection-name>
OPTIONS (database = '<database>');
```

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
