---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/snowflake_pem/02_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-pem"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Snowflake (PEM private key) - Create a connection

[← Requirements](<01_Requirements.md>) · [Case-sensitive database identifiers →](<03_Case_sensitive_database_identifier.md>) · section 2/3 of [Run federated queries on Snowflake (PEM private key)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Snowflake data that is not managed by Azure Databricks. Authenticate using a PEM private key.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-pem](https://learn.microsoft.com/en-us/azure/databricks/query-federation/snowflake-pem); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Snowflake**.
5. For **Auth type**, select `PEM Private Key` from the drop-down menu.
6. (Optional) Add a comment.
7. Click **Next**.
8. Enter the following authentication and connection details for your Snowflake warehouse.

   - **Host**: For example, `snowflake-demo.east-us-2.azure.snowflakecomputing.com`
   - **Port**: For example, `443`
   - **User**: For example, `snowflake-user`
   - **PEM private key**: The unencrypted private key from your RSA key pair, in PEM format. Remove the header and footer lines and all line breaks, and enter the key as a single continuous string.
   - (Optional) **Expires in secs**: The expiration time (in seconds) for the connection made with a private key. If not specified, defaults to no expiration.
9. Click **Next**.
10. On the **Connection details** page, specify the following:

    - **Snowflake warehouse**: For example, `my-snowflake-warehouse`
    - (Optional) **Proxy host**: Host of the proxy used to connect to Snowflake. You must also select **Use proxy** and specify **Proxy port**.
    - (Optional) **Use proxy**: Whether to connect to Snowflake using a proxy server.
    - (Optional) **Proxy port**: Port of the proxy used to connect to Snowflake. You must also select **Use proxy** and specify **Proxy host**.
    - (Optional) **Snowflake role**: The default security role to use for the session after connecting.
11. Click **Next**.
12. On the **Catalog basics** page, enter a name for the foreign catalog. A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog.
13. (Optional) Click **Test connection** to confirm that it works.
14. Click **Create catalog**.
15. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
16. Change the **Owner** who will be able to manage access to all objects in the catalog. Start typing a principal in the text field, and then click the principal in the returned results.
17. Grant **Privileges** on the catalog. Click **Grant**:

    1. Specify the **Principals** who will have access to objects in the catalog. Start typing a principal in the text field, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
18. Click **Next**.
19. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
20. (Optional) Add a comment.
21. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
CREATE CONNECTION <connection-name> TYPE snowflake
OPTIONS (
  host '<hostname>',
  port '<port>',
  sfWarehouse '<warehouse-name>',
  user '<user>',
  pem_private_key '<pem-private-key>',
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
  pem_private_key secret ('<secret-scope>','<secret-key-pem-private-key>'),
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

## Format the PEM private key

You must provide the unencrypted PEM private key as a single continuous string:

- Remove the first and last lines of the key file, including the `BEGIN PRIVATE KEY` and `END PRIVATE KEY` delimiter lines. Each line is enclosed in five dashes on either side.
- Remove all line breaks so the entire key value is on one line.

This applies to both the Catalog Explorer **PEM private key** field and the SQL `pem_private_key` option. To generate an unencrypted key, see [Limitations](#limitations).
