---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_internal/01_Requirements_Step_1_Connect_Unity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Hive metastore federation for a legacy workspace Hive metastore - Requirements + Step 1: Connect Unity Catalog to your Hive metastore

[← overview](<_index.md>) · [Step 2: Create external locations for data in your internal legacy Hive metastore →](<02_Step_2_Create_external_locations_f.md>) · section 1/3 of [Enable Hive metastore federation for a legacy workspace Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to enable Hive metastore federation for internal Azure Databricks workspace Hive metastores. Hive metastore federation enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Review the list of services and features supported by Hive metastore federation: [Requirements and feature support](<../hms_federation_concepts/_index.md>).

Specific requirements are listed for each step below.

In this step, you create a *connection*, a Unity Catalog securable object that specifies a path and credentials for accessing a database system, in this case your Azure Databricks workspace's legacy Hive metastore.

### Requirements

- The `CREATE CONNECTION` privilege on the Unity Catalog metastore.

### Create the connection

A connection specifies a path and credentials for accessing an external database system. To create a connection, you can use Catalog Explorer or the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

Note

You can also use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

When configuring a connection to your legacy Azure Databricks Hive metastore, include the option `"builtin": "true"` in the API request.

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) icon and select **Create a connection** from the menu.
3. On the **Connection basics** page, enter a user-friendly **Connection name**.
4. Select a **Connection type** of **Hive Metastore** and **Metastore type** of **Internal**.
5. (Optional) Add a comment.
6. Click **Next**.
7. (Optional) On the **Connection details** page, enter the fully qualified path to the Hive **Warehouse directory**.

   You need this only if you don't want to use the default location.
8. Click **Create connection**.
9. On the **Catalog basics** page, enter a name for the foreign catalog.
10. For **Authorized paths**, choose cloud storage paths that can be accessed via the catalog. Only tables falling under these paths can be queried via the federated catalog. Paths must be covered by external locations. For more information, see [What are authorized paths?](<../hms_federation_concepts/_index.md>).

    You can edit authorized paths after creating the catalog. See [What are authorized paths?](<../hms_federation_concepts/_index.md>).
11. Click **Create catalog**.
12. On the **Access** page, select the workspaces in which users can access the catalog you created. You can select **All workspaces have access**, or click **Assign to workspaces**, select the workspaces, and then click **Assign**.
13. Add an **Owner** who will be able to manage access to all objects in the catalog. Start typing a user or group in the text box, and then click the user or group in the returned results.
14. Grant **Privileges** on the catalog.

    1. Click **Grant**.
    2. Specify the **Principals** who will have access to objects in the catalog. Start typing a user or group in the text box, and then click the user or group in the returned results.
    3. Select the **Privilege presets** to grant to each user or group. All account users are granted `BROWSE` by default.
       - Select **Data Reader** from the drop-down menu to grant `read` privileges on objects in the catalog.
       - Select **Data Editor** from the drop-down menu to grant `read` and `modify` privileges on objects in the catalog.
       - Manually select the privileges to grant.
    4. Click **Grant**.
15. Click **Next**.
16. On the **Metadata** page, optionally specify tags as key-value pairs. For more information, see [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
17. (Optional) Add a comment.
18. Click **Save**.

#### SQL

Run the following command in a notebook or the SQL query editor.

```sql
CREATE CONNECTION IF NOT EXISTS <connection-name> TYPE hive_metastore
  OPTIONS (
    builtin true,
    warehouse_directory '/path/to/warehouse-directory' );
```

Include `warehouse_directory` only if you don't want to use the default Hive warehouse directory location for your Hive metastore from the cluster configuration. This path is used to derive the location of managed tables or schemas when they are created from the federated catalog.
