---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/07_Ownership_and_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Ownership and permissions

[← Capacity planning](<06_Capacity_planning.md>) · [Delete a synced table →](<08_Delete_a_synced_table.md>) · section 7/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A synced table is owned by the internal `databricks_writer_<dbid>` role, not by the user who created it, because the sync pipeline manages it (see [Postgres roles](<../postgres_roles/_index.md>)). Owner-only commands, such as configuring row-level security, can't be run directly on a synced table.

Note

This is an exception to the general Postgres rule, where objects you create yourself are owned by your Azure Databricks identity if its login exists as a role in Postgres. The pipeline creates synced tables on your behalf.

### Access for the user who creates a synced table

When you create a synced table, your Azure Databricks identity is automatically granted access to use it. No `databricks_superuser` action is required. Your identity is granted the following privileges on the synced table:

| Object | Privileges | Purpose |
| --- | --- | --- |
| Synced table | `SELECT`, `DELETE`, `TRUNCATE` | Read or clear the table |
| Schema | `USAGE`, `CREATE` | Use the schema and create objects such as indexes |

You aren't granted `INSERT` or `UPDATE`. The pipeline owns the table's data, so direct writes are overwritten on the next refresh. `DELETE` and `TRUNCATE` only clear the table. The next refresh repopulates the table from the source.

This access is derived from your Unity Catalog permissions on the synced table and is managed in Unity Catalog. To change it, update the user's Unity Catalog permissions. You can't `REVOKE` it from a Azure Databricks identity directly in Postgres.

Note

This access is tied to the identity that created the synced table. Changing the pipeline's **Run as** identity doesn't reassign it. To use a different owning identity, re-create the synced table under that identity.

### Manage synced table access

After a synced table is created, the `databricks_superuser` can read a synced table from Postgres. The `databricks_superuser` has `pg_read_all_data`, which lets this role read from all tables. It also has the `pg_write_all_data` privilege, which lets this role write to all tables. This means that a `databricks_superuser` can also write to a synced table in Postgres. Lakebase supports this writing behavior in case you need to make urgent changes in your target table. However, Azure Databricks recommends making fixes in your source table instead.

- The `databricks_superuser` can also grant these privileges to other users:

  ```sql
  GRANT USAGE ON SCHEMA synced_table_schema TO user;
  ```

  ```sql
  GRANT SELECT ON synced_table_name TO user;
  ```
- The `databricks_superuser` can revoke these privileges:

  ```sql
  REVOKE USAGE ON SCHEMA synced_table_schema FROM user;
  ```

  ```sql
  REVOKE {SELECT | INSERT | UPDATE | DELETE} ON synced_table_name FROM user;
  ```

### Manage synced table operations

The `databricks_superuser` can manage which users are authorized to perform specific operations on a synced table. The supported operations for synced tables are:

- `CREATE INDEX`
- `ALTER INDEX`
- `DROP INDEX`
- `DROP TABLE`

All other DDL operations are denied for synced tables.

To grant these privileges to additional users, the `databricks_superuser` must first create an extension on `databricks_auth`:

```sql
CREATE EXTENSION IF NOT EXISTS databricks_auth;
```

Then the `databricks_superuser` can add a user to manage a synced table:

```sql
SELECT databricks_synced_table_add_manager('"synced_table_schema"."synced_table"'::regclass, '[user]');
```

The `databricks_superuser` can remove a user from managing a synced table:

```sql
SELECT databricks_synced_table_remove_manager('[table]', '[user]');
```

The `databricks_superuser` can view all managers:

```sql
SELECT * FROM databricks_synced_table_managers;
```
