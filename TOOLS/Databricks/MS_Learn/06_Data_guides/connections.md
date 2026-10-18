---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/connections"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/connections"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage connections for Lakehouse Federation

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/connections)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage Azure Databricks Lakehouse Federation connections, including listing, managing permissions, and dropping them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/connections](https://learn.microsoft.com/en-us/azure/databricks/query-federation/connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to list all Lakehouse Federation connections defined in a Unity Catalog metastore, get connection details, grant connection permissions, and drop connections using Catalog Explorer and SQL statements in notebooks or the Databricks SQL query editor. A *connection* is a securable object in Unity Catalog that specifies a path and credentials for accessing an external database system.

See also [Create a connection](<database_federation/_index.md>).

If you prefer to use the REST API, see [Azure Databricks reference documentation](https://learn.microsoft.com/en-us/azure/databricks/reference/api).

## List connections

**Permissions required**: The list of connections returned depends on your role and permissions. Users with the `USE CONNECTION` privilege on the metastore see all connections. Otherwise, you can view only the connections for which you are the connection object owner or have some privilege on.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Connections** from the menu.

   The connections you have permission to see are listed, along with the URL, create date, owner, and comment.

### SQL

Run the following command in a notebook or the Databricks SQL query editor. Optionally, replace `<pattern>` with a [`LIKE` predicate](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/like).

```sql
SHOW CONNECTIONS [LIKE <pattern>];
```

## Get connection details

**Permissions required**: Connection owner, `USE CONNECTION` privilege on the metastore, or some privilege on the connection.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Connections** from the menu.
3. Find the connection and select it to view details.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
DESCRIBE CONNECTION <connection-name>;
```

## Grant and revoke permissions on connections

You can grant permission to use a connection to create foreign catalogs or to view details about a connection:

- `CREATE FOREIGN CATALOG` grants the ability to create a foreign catalog as a read-only mirror of a database in the data source described by the connection.
- `USE CONNECTION` grants the ability to use the connection in Lakeflow pipelines to ingest data from the data source into Azure Databricks. However, if granted at the metastore level, it only allows viewing the details of connections in the metastore. Users must still be granted `USE CONNECTION` on individual connections to use them.

**Permissions required**: Metastore admin or connection owner.

### Catalog Explorer

To grant permission to use a connection:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Connections** from the menu.
3. Find the connection and select it.
4. On the **Permissions** tab, click **Grant**.
5. On the **Grant on `<connection-name>`** dialog, start typing the user or group name or click the user menu to browse and select users and groups.
6. Select the privileges you want to grant.

   See the privilege descriptions in the section introduction.
7. Click **Grant**.

To revoke a connection privilege:

1. Follow the preceding steps to get to the **Permissions** tab for the connection.
2. Select the user or group whose privilege you want to revoke.
3. Click **Revoke** both on the tab and on the confirmation dialog.

### SQL

To grant the ability to create a foreign catalog using a connection, run the following command in a notebook or the Databricks SQL query editor.

```sql
GRANT CREATE FOREIGN CATALOG ON CONNECTION <connection-name> TO <user-name>;
```

To grant the ability to view the connection, run the following:

```sql
GRANT USE CONNECTION ON CONNECTION <connection-name> TO <user-name>;
```

To revoke a privilege, run the following, where `<privilege>` is one of the privileges on the connection granted to the user:

```sql
REVOKE <privilege> ON CONNECTION <connection-name> FROM <user-name>;
```

## Drop connections

**Permissions required**: Connection owner

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Connections** from the menu.
3. Find the connection and select it.
4. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Delete**.
5. On the confirmation dialog, click **Delete**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
DROP CONNECTION [IF EXISTS] <connection-name>;
```
