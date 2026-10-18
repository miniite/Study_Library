---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/databricks/02_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on another Databricks workspace - Create a connection

[← Requirements](<01_Requirements.md>) · [Create a foreign catalog →](<03_Create_a_foreign_catalog.md>) · section 2/4 of [Run federated queries on another Databricks workspace](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on data that is in another Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks](https://learn.microsoft.com/en-us/azure/databricks/query-federation/databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. On the **Connection basics** page of the **Set up connection** wizard, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Databricks**.
5. (Optional) Add a comment.
6. Click **Next**.
7. On the **Authentication** page, enter the following connection properties for the other Databricks instance:
   - **Host**: Workspace instance name. To learn how to get the workspace instance name, see [Get identifiers for workspace objects](<../../05_Workspace_UI/workspace_details.md>).
   - **Personal access token**: A Azure Databricks personal access token that enables access to the target workspace.. To learn how to get a token, see [Authenticate with Azure Databricks personal access tokens (legacy)](<../../23_Developers/pat/_index.md>). For connections, Databricks recommends using a personal access token for a service principal.
   - **HTTP path**: The HTTP path for your SQL warehouse. To get the path, go to **SQL > SQL Warehouses** in the sidebar, select the SQL warehouse, go to the **Connection details** tab, and copy the value for **HTTP path**.
8. Click **Create connection**.
9. On the **Catalog basics** page, enter the catalog name in the other Azure Databricks workspace that can be mapped to a catalog object in this metastore.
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

Run the following command in a notebook or the Databricks SQL query editor, replacing the following:

- `<connection-name>`: User-friendly name for the connection you're creating.
- `<workspace-instance>`: The target workspace instance. To learn how to get the workspace instance name, see [Get identifiers for workspace objects](<../../05_Workspace_UI/workspace_details.md>).
- `<sql-warehouse-path>`: The HTTP path for your SQL warehouse. To get the path, go to **SQL > SQL Warehouses** in the sidebar, select the SQL warehouse, go to the **Connection details** tab, and copy the value for **HTTP path**.
- `<personal-access-token>`: A Azure Databricks personal access token that enables access to the target workspace. To learn how to get a token, see [Authenticate with Azure Databricks personal access tokens (legacy)](<../../23_Developers/pat/_index.md>). For connections, Databricks recommends that you use a service principal's personal access token.

```sql
CREATE CONNECTION <connection-name> TYPE databricks
OPTIONS (
  host '<workspace-instance>',
  httpPath '<sql-warehouse-path>',
  personalAccessToken '<personal-access-token>'
);
```

We recommend that you use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE databricks
OPTIONS (
  host '<workspace-instance>',
  httpPath '<sql-warehouse-path>',
  personalAccessToken secret ('<secret-scope>','<secret-key-password>')
)
```

For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
