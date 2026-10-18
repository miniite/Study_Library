---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_external/01_Requirements_Step_1_Connect_Unity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-external"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Hive metastore federation for an external Hive metastore - Requirements + Step 1: Connect Unity Catalog to your external Hive metastore

[← overview](<_index.md>) · [Step 2: Create external locations for data in your Hive metastore →](<02_Step_2_Create_external_locations_f.md>) · section 1/4 of [Enable Hive metastore federation for an external Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to enable Hive metastore federation for external metastores. Hive metastore federation enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-external](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-external); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Review the list of services and features supported by Hive metastore federation: [Requirements and feature support](<../hms_federation_concepts/_index.md>).

Specific requirements are listed for each step below.

In this step, you create a *connection*, a Unity Catalog securable object that specifies a path and credentials for accessing a database system, in this case your Hive metastore.

### Requirements

You must have the following:

- A username and password that grants access to the database system that hosts the Hive metastore.
- The url to the database (host and port).
- The database name.
- The `CREATE CONNECTION` privilege on the Unity Catalog metastore. Metastore admins have this privilege by default.

### Create the connection

To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) icon and select **Create a connection** from the menu.
3. On the **Connection basics** page, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Hive Metastore** and **Metastore type** of **External**.
5. (Optional) Add a comment.
6. Click **Next**.
7. On the **Authentication** page, enter the following for your host database:

   - **Host**: For example, `mysql-demo.lb123.us-west-2.rds.amazonaws.com`
   - **Port**: For example, `3306`
   - **User**: For example, `mysql_user`
   - **Password**: For example, `password123`
8. Click **Next**.
9. On the **Connection details** page, select or enter the following for your host database:

   - **Database type**: Select **MySQL**, **SQLSERVER**, or **POSTGRESQL**.
   - **Version**: Supported Hive metastore versions include 0.13, 2.3, and 3.1.
   - **Database**: The name of the database you are connecting to.
   - (Optional) **Encrypt connection**: Enables SSL/TLS encryption for the connection. This option is enabled (`true`) by default. Setting this to `false` is not safe and can lead to data being transferred unencrypted over the network. Do not disable encryption unless you are connecting to a server within a trusted network.
   - (Optional) **Trust server certificate**: This option is only applicable if **Encrypt connection** is enabled (`true`). If the database instance does not use a CA signed server certificate, enabling **Trust server certificate** bypasses the check of the root CA of the server certificate.
10. Click **Create connection**.
11. On the **Catalog basics** page, enter a name for the foreign catalog.
12. For **Authorized paths**, choose cloud storage paths that can be accessed via the catalog. Only tables falling under these paths can be queried via the federated catalog. Paths must be covered by external locations. For more information, see [What are authorized paths?](<../hms_federation_concepts/_index.md>).

    You can edit authorized paths after creating the catalog. See [What are authorized paths?](<../hms_federation_concepts/_index.md>).
13. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
14. Add an **Owner** who will be able to manage access to all objects in the catalog. Start typing a user or group in the text box, and then click the user or group in the returned results.
15. Grant **Privileges** on the catalog.

    1. Click **Grant**.
    2. Specify the **Principals** who will have access to objects in the catalog. Start typing a user or group in the text box, and then click the user or group in the returned results.
    3. Select the **Privilege presets** to grant to each user or group. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    4. Click **Grant**.
16. Click **Next**.
17. On the **Metadata** page, optionally specify tags as key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
18. (Optional) Add a comment.
19. Click **Save**.

#### SQL

Run the following command in a notebook or the SQL query editor.

```sql
CREATE CONNECTION <connection-name> TYPE hive_metastore
OPTIONS (
  host '<hostname>',
  port '<port>',
  user '<user>',
  password '<password>',
  database '<database-name>',
  db_type 'MYSQL',
  version '2.3'
);
```

We recommend that you use Azure Databricks [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE hive_metastore
OPTIONS (
  host '<hostname>',
  port '<port>',
  user secret ('<secret-scope>','<secret-key-user>'),
  password secret ('<secret-scope>','<secret-key-password>'),
  database '<database-name>',
  db_type 'MYSQL',
  version '2.3'
);
```

If you must use plaintext strings in notebook SQL commands, avoid truncating the string by escaping special characters like `$` with `\`. For example: `\$`.

For information about setting up secrets, see [Secret management](<../../26_Security_compliance/secrets/_index.md>).
