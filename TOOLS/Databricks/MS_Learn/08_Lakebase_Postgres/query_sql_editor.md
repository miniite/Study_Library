---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/query_sql_editor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-sql-editor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query from SQL editor in the workspace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-sql-editor)

<!-- explainer:start -->
> **From Microsoft Learn** - Query your Lakebase database from the workspace SQL editor by connecting directly to Lakebase compute or registering in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-sql-editor](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-sql-editor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to query databases in your Lakebase project from the SQL editor in the analytics and AI workspace using two different connection methods.

The SQL editor in the workspace is a collaborative SQL workspace where you can author queries, find data catalogs, create visualizations, and share results with colleagues. It has advanced features for analytics, collaboration, and automation.

Note

For Postgres-native features like `EXPLAIN`/`ANALYZE` and meta-commands (`\dt`, `\d`, `\l`), use the Lakebase SQL Editor. See [Query from Lakebase SQL Editor](<sql_editor.md>).

For complete information about SQL editor capabilities, see [Write queries and explore data in the SQL editor](<../09_Data_warehousing/sql_editor.md>).

## Connection methods

You can connect to your Lakebase database from the SQL editor using two methods:

1. **[Direct compute connection](#connect-directly-lakebase-compute)**: Connect directly to your Lakebase compute for immediate query access to a specific project and branch.
2. **[Unity Catalog registration](#register-database-unity-catalog)**: Register your database in Unity Catalog to enable federated queries, unified governance, and cross-source analytics.

### Choose your connection method

| Feature | Direct compute connection | Unity Catalog registration |
| --- | --- | --- |
| **Data access** | Full read-write access to your Lakebase database | Read-only access through Unity Catalog |
| **Best for** | Working primarily with Lakebase data without combining it with other data sources | Combining Lakebase data with other Unity Catalog tables in federated queries |
| **Setup complexity** | Immediate access to query a specific database without registration | Requires catalog registration and Unity Catalog privileges |
| **Governance** | No Unity Catalog governance features | Unified governance controls (permissions, lineage, audit logs) |
| **Access control** | Postgres role-based permissions only | Centralized discovery and access control across multiple data sources |
| **Use cases** | Direct database operations and modifications | Dashboards and applications that integrate transactional and analytical data |

## Method 1: Connect directly to Lakebase compute

Use this method to connect directly to your Lakebase compute for immediate query access.

### Prerequisites

If you're not the project owner, verify you have:

- **Postgres role**: A corresponding Postgres role to access the database. See [Manage Postgres roles](<postgres_roles/_index.md>).
- **Database permissions**: The necessary permissions to access the database, schema, or table. See [Manage permissions](<manage_roles_permissions.md>).

If you lack the necessary role or permissions, contact the project owner to request access.

Note

The Lakebase compute must be in an active state to attach to it. If the compute is idle, you can't attach. Computes typically become inactive when [scale to zero](<scale_to_zero.md>) is enabled and there's no database activity.

To activate an idle compute, run a query in the Lakebase SQL Editor or disable scale to zero to ensure your compute remains active. See [Scale to zero](<scale_to_zero.md>).

To connect directly to your Lakebase compute:

1. Use the app switcher to go to **Analytics and AI**.
2. Open the SQL editor by clicking ![SQL Editor Icon](<../_media/sql_editor_icon_36387b_50f513.png>) **SQL Editor** in the sidebar.
3. From the compute drop-down menu, select **More...**

![Connect menu](<../_media/dbx_sql_editor_select_more_c022e3_917f54.png>)

4. On the **Attach to an existing compute resource** dialog, select **Lakebase Postgres**, choose the **Autoscaling** option, and then select your **Project** and **Branch**.

![Attach to LKB project and branch](<../_media/dbx_sql_editor_attach_41d61a_88952d.png>)

5. Click **Attach** to connect.

### Example queries with direct connection

After connecting, you can run standard Postgres SQL queries against your Lakebase database.

**Create a table, insert data, and query it:**

```sql
CREATE TABLE IF NOT EXISTS playing_with_lakebase(id SERIAL PRIMARY KEY, name TEXT NOT NULL, value REAL);
INSERT INTO playing_with_lakebase(name, value)
SELECT LEFT(md5(i::TEXT), 10), random() FROM generate_series(1, 10) s(i);
SELECT * FROM playing_with_lakebase;
```

**Query a specific table:**

```sql
SELECT * FROM public.playing_with_lakebase;
```

Important

**Limitations with direct connection:**

- **Federated queries not supported**: You can only query the connected Lakebase project and branch. You can't combine Lakebase data with other Unity Catalog tables in a single query.
- **Postgres meta-commands not supported**: The [Postgres meta-commands](<connect_psql.md#meta-commands>) (like `\dt`, `\d`, `\l`) that work in the Lakebase SQL Editor don't work in the SQL editor (Lakehouse).

## Method 2: Register database in Unity Catalog

Use this method to register your Lakebase database in Unity Catalog, enabling federated queries and unified governance across your data sources.

### Prerequisites

Verify you have:

- **Postgres role**: A corresponding Postgres role to access the database. See [Manage Postgres roles](<postgres_roles/_index.md>).
- **Database permissions**: The necessary permissions to access the database, schema, or table. See [Manage permissions](<manage_roles_permissions.md>).
- **Unity Catalog privileges**: `CREATE CATALOG` privileges on the Unity Catalog metastore to register the database
- **Compute**: A serverless SQL warehouse or [serverless compute for notebooks and jobs](<../18_Compute/serverless.md>). Pro and classic SQL warehouses and classic compute aren't supported and return a `PERMISSION_DENIED` error.

If you lack the necessary role or permissions, contact the project owner to request access.

Important

Lakebase catalogs require serverless compute. If you see a `PERMISSION_DENIED` error when querying from the SQL editor, open the warehouse drop-down and switch to a serverless SQL warehouse.

### Register your database

To register a Lakebase database in Unity Catalog:

1. Use the app switcher to go to **Analytics and AI**.
2. In Catalog Explorer, click the plus button and **Create a catalog**.
3. Enter a catalog name (for example, `lakebase_catalog`).
4. Select **Lakebase Postgres** as the catalog type, then choose the **Autoscaling** option.
5. Select your project, branch, and Postgres database.
6. Click **Create**.

The catalog appears in Catalog Explorer, where you can find schemas, tables, and views.

### Query through Unity Catalog

After registration, query your Lakebase database from a serverless SQL warehouse or from notebooks and jobs running on serverless compute.

**Query a registered database:**

```sql
-- Query a registered Lakebase database
SELECT * FROM chatbot_catalog.public.conversations
WHERE created_at >= current_date - INTERVAL 7 DAYS;
```

**Combine Lakebase and lakehouse data:**

```sql
-- Join Lakebase and Unity Catalog data
SELECT
  c.conversation_id,
  c.user_id,
  c.agent_response,
  u.user_name,
  u.subscription_tier
FROM chatbot_catalog.public.conversations c
JOIN main.user_analytics.users u
  ON c.user_id = u.user_id;
```

For information about Unity Catalog permissions and granting access to other users, see [Permissions and access control](<register_uc/03_Explore_registered_databases.md#permissions-and-access-control>).

Important

**Limitations with Unity Catalog registration:**

- **Read-only access**: Catalogs registered from Lakebase databases are read-only through Unity Catalog. To modify data, use the Lakebase SQL Editor or connect directly to your database.
- **Single database per catalog**: Each Unity Catalog catalog represents one Lakebase database. To expose multiple databases, register each one separately.
- **Metadata sync**: Unity Catalog caches metadata to reduce Postgres requests. New objects may not appear immediately. Click ![Refresh Schema Icon](<../_media/refresh_schema_icon_9df5d4_c63ab7.png>) to trigger a full refresh.
- **Branched database registration**: Registering a branched database as a separate catalog is not yet supported. Branches inherit Unity Catalog registration metadata from their parent, which causes new catalog registration to fail.

For complete information about registering databases in Unity Catalog, see [Register a Lakebase database in Unity Catalog](<register_uc/_index.md>).

## Additional resources

- [Use the Lakebase SQL Editor](<sql_editor.md>)
- [Manage Postgres roles](<postgres_roles/_index.md>)
- [Configure scale to zero](<scale_to_zero.md>)
