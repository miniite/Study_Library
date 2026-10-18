---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/postgresql/02_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on PostgreSQL - Create a connection

[← Requirements](<01_Requirements.md>) · [Create a foreign catalog →](<03_Create_a_foreign_catalog.md>) · section 2/5 of [Run federated queries on PostgreSQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on PostgreSQL data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql](https://learn.microsoft.com/en-us/azure/databricks/query-federation/postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **PostgreSQL**.
5. (Optional) Add a comment.
6. Click **Next**.
7. On the **Authentication** page, enter the following connection properties for your PostgreSQL instance.
   - **Host**: For example, `postgres-demo.lb123.us-west-2.rds.amazonaws.com`
   - **Port**: For example, `5432`
   - **User**: For example, `postgres_user`
   - **Password**: For example, `password123`
   - **userProvidedServerCertificate**: Optional. The PEM-encoded public certificate of your PostgreSQL instance. The connection is always encrypted with SSL, and this certificate verifies the server's identity during the TLS handshake. Provide it when your server presents a certificate from a private or internal certificate authority that is not in the default trust store. It is an alternative to setting `trustServerCertificate` to `true`, which skips that verification. If you both provide a certificate and set `trustServerCertificate` to `true`, the provided certificate takes precedence. Hostname verification is performed as part of the TLS handshake (`sslmode=verify-full`): the connection fails if the hostname on the certificate does not match the requested hostname. Set `sslmode` to `verify-ca` to validate the certificate chain without hostname verification.
8. Click **Create connection**.
9. On the **Catalog basics** page, enter a name for the foreign catalog. A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog.
10. (Optional) Click **Test connection** to confirm that it works.
11. Click **Create catalog**.
12. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
13. Change the **Owner** who will be able to manage access to all objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
14. Grant **Privileges** on the catalog. Click **Grant**:
    1. Specify the **Principals** who will have access to objects in the catalog. Start typing a principal in the text box, and then click the principal in the returned results.
    2. Select the **Privilege presets** to grant to each principal. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    3. Click **Grant**.
15. Click **Next**.
16. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
17. (Optional) Add a comment.
18. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
CREATE CONNECTION <connection-name> TYPE postgresql
OPTIONS (
  host '<hostname>',
  port '<port>',
  user '<user>',
  password '<password>'
);
```

We recommend that you use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE postgresql
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>')
)
```

To verify the server's identity during the TLS handshake (for example, when your PostgreSQL server presents a certificate from a private or internal certificate authority that is not in the default trust store), pass the server's PEM-encoded certificate in the `userProvidedServerCertificate` option. The connection is always encrypted with SSL. This option is an alternative to `trustServerCertificate` and takes precedence over it.

```sql
CREATE CONNECTION <connection-name> TYPE postgresql
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>'),
  userProvidedServerCertificate '<pem-encoded-certificate>'
)
```

For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
