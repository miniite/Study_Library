---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/oracle/02_Create_an_Azure_Databricks_connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Oracle - Create an Azure Databricks connection

[← Requirements](<01_Requirements.md>) · [Create a foreign catalog →](<03_Create_a_foreign_catalog.md>) · section 2/5 of [Run federated queries on Oracle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Oracle data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle](https://learn.microsoft.com/en-us/azure/databricks/query-federation/oracle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In the Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click ![Plug icon.](<../../_media/plugicon_2bad2d_2dd789.svg>) **Connect**, then click **Connections**.
3. Click the **Create connection** button.
4. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
5. Select a **Connection type** of **Oracle**.
6. (Optional) Add a comment.
7. Click **Next**.
8. On the **Authentication** page, enter the following for the Oracle instance:
   - **Host**: For example, `oracle-demo.123456.rds.amazonaws.com`
   - **Port**: For example, `1521`
   - **User**: For example, `oracle_user`
   - **Password**: For example, `password123`
   - **Encryption protocol**: `Native Network Encryption` (default) or `Transport Layer Security`
   - **User-provided server certificate**: Optional. The PEM-encoded public certificate of your Oracle instance, used to verify the server's identity during the TLS handshake. Provide it when your server presents a certificate from a private or internal certificate authority that is not in the default trust store. A user-provided server certificate requires an **Encryption protocol** of `Transport Layer Security`. Hostname verification is performed as part of the TLS handshake. The connection fails if the hostname on the certificate does not match the requested hostname.
   - **Timezone as region**: Optional. Enabled by default. Controls whether the connection reports its session time zone to Oracle as a named region (enabled) or as a fixed UTC offset (disabled). Disable it only to work around the `timezone region not found` error. See [ORA-01882: timezone region not found](#timezone-not-found).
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
17. On the **Metadata** page, specify tags key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
18. (Optional) Add a comment.
19. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE CONNECTION <connection-name> TYPE oracle
OPTIONS (
  host '<hostname>',
  port '<port>',
  user '<user>',
  password '<password>',
  encryption_protocol '<protocol>', -- optional
  timezone_as_region '<true-or-false>' -- optional
);
```

`timezone_as_region` controls whether the connection reports its session time zone to Oracle as a named region such as `America/Los_Angeles` (`true`, the default) or as a fixed UTC offset such as `-08:00` (`false`). Set it to `false` only to work around the `timezone region not found` error. See [ORA-01882: timezone region not found](#timezone-not-found).

Databricks recommends that you use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE oracle
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>'),
  encryption_protocol '<protocol>' -- optional
)
```

To verify the server's identity during the TLS handshake (for example, when your Oracle server presents a certificate from a private or internal certificate authority that is not in the default trust store), pass the server's PEM-encoded certificate in the `userProvidedServerCertificate` option. A user-provided server certificate requires `encryption_protocol` set to `TLS`.

```sql
CREATE CONNECTION <connection-name> TYPE oracle
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>'),
  encryption_protocol 'TLS',
  userProvidedServerCertificate '<pem-encoded-certificate>'
)
```

If you must use plaintext strings in notebook SQL commands, avoid truncating the string by escaping special characters like `$` with `\`. For example: `\$`.

For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
