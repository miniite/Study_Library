---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/sql_server/02_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Microsoft SQL Server - Create a connection

[← Requirements](<01_Requirements.md>) · [Create a foreign catalog →](<03_Create_a_foreign_catalog.md>) · section 2/5 of [Run federated queries on Microsoft SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure Databricks Lakehouse Federation to run federated queries on Microsoft SQL Server data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server](https://learn.microsoft.com/en-us/azure/databricks/query-federation/sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **SQL Server**.
5. Select an **Auth type** of **OAuth**, **OAuth Machine to Machine**, or **Username and password** (basic authentication).
6. (Optional) Add a comment.
7. Click **Next**.
8. On the **Authentication** page, enter the following connection properties for your SQL Server instance. Properties that are specific to the authentication method you selected are preceded by the `Auth type` in parentheses.

   - **Host**: Your SQL server.
   - (Basic authentication) **Port**
   - (Basic authentication) **trustServerCertificate**: Defaults to `false`. When set to `true`, the transport layer uses SSL to encrypt the channel and bypasses the certificate chain to validate trust. Leave this set to the default unless you have a specific need to bypass trust validation.
   - (Basic authentication) **userProvidedServerCertificate**: Optional. The PEM-encoded public certificate of your SQL Server instance. The connection is always encrypted with SSL, and this certificate verifies the server's identity during the TLS handshake. Provide it when your server presents a certificate from a private or internal certificate authority that is not in the default trust store. It is an alternative to setting `trustServerCertificate` to `true`, which skips that verification. If you both provide a certificate and set `trustServerCertificate` to `true`, the provided certificate takes precedence. Hostname verification is performed as part of the TLS handshake: the connection fails if the hostname on the certificate does not match the requested hostname.
   - (Basic authentication) **User**
   - (Basic authentication) **Password**
   - (OAuth) Enter the connection details that you gathered in [Configure Microsoft Entra ID for SQL Server federation](<../sql_server_entra.md>).
9. Click **Create connection**.
10. (Basic authentication) On the **Connection details** page, specify the following:

    - **Trust server certificate**: This is deselected by default. When selected, the transport layer uses SSL to encrypt the channel and bypasses the certificate chain to validate trust. Leave this set to the default unless you have a specific need to bypass trust validation.
    - **User-provided server certificate**: Optional. The PEM-encoded public certificate of your SQL Server instance. The connection is always encrypted with SSL, and this certificate verifies the server's identity during the TLS handshake. Provide it when your server presents a certificate from a private or internal certificate authority that is not in the default trust store. It is an alternative to selecting **Trust server certificate**, which skips that verification. If you both provide a certificate and select **Trust server certificate**, the provided certificate takes precedence.
    - **Application intent**: The application workload type when connecting to a server.
11. Click **Next**.
12. On the **Catalog basics** page, enter a name for the foreign catalog. A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog.
13. Click **Create catalog**.
14. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
15. Change the **Owner** who will be able to manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
16. Grant **Privileges** on the catalog. Click **Grant**:

    1. Specify the **Principals** who will have access to objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
17. Click **Next**.
18. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
19. (Optional) Add a comment.
20. Click **Save**.

Note

(OAuth) The Azure Entra ID OAuth endpoint must be accessible from Azure Databricks control plane IPs. See [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions).

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
CREATE CONNECTION <connection-name> TYPE sqlserver
OPTIONS (
  host '<hostname>',
  port '<port>',
  user '<user>',
  password '<password>'
);
```

We recommend that you use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE sqlserver
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>')
)
```

For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).

To verify the server's identity during the TLS handshake (for example, when your SQL Server presents a certificate from a private or internal certificate authority that is not in the default trust store), pass the server's PEM-encoded certificate in the `userProvidedServerCertificate` option. The connection is always encrypted with SSL. This option is an alternative to `trustServerCertificate` and takes precedence over it.

```sql
CREATE CONNECTION <connection-name> TYPE sqlserver
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>'),
  userProvidedServerCertificate '<pem-encoded-certificate>'
)
```
