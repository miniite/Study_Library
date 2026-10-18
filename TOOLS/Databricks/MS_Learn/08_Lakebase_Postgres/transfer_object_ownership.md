---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/transfer_object_ownership"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/transfer-object-ownership"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transfer Postgres object ownership

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/transfer-object-ownership)

<!-- explainer:start -->
> **From Microsoft Learn** - Transfer ownership of Postgres objects to a Azure Databricks group role in Lakebase using a temporary intermediate role.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/transfer-object-ownership](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/transfer-object-ownership); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Lakebase, use a temporary shared role as an intermediate step to transfer Postgres object ownership between roles. You can't do this directly with a standard `ALTER TABLE ... OWNER TO` command.

Note

This page covers transferring ownership to a Azure Databricks group role. To grant access to objects without changing ownership, see [Manage database permissions](<manage_roles_permissions.md>).

## Prerequisites

- The target Azure Databricks group exists in your workspace. To create a group: In Lakehouse, go to **Settings** > **Identity and access** > **Groups** > **Add Group**.
- The current object owner is a member of the target group. To add a member: In Lakehouse, go to **Settings** > **Identity and access** > **Groups** > your group > **Add member**.
- A Postgres role exists for the Azure Databricks group. See [Create an OAuth role for Azure Databricks identities](<postgres_roles/_index.md>) to add a Postgres role for the group.

## Transfer ownership of a single object

1. Connect as the `<current_owner>` role (the role that currently owns the table), then create a temporary shared ownership role:

   ```sql
   CREATE ROLE temp_table_owners NOLOGIN;
   ```
2. Grant schema permissions to the temporary role:

   ```sql
   GRANT USAGE, CREATE ON SCHEMA public TO temp_table_owners;
   ```
3. Grant membership in the temporary role to the current owner and the target group:

   ```sql
   GRANT temp_table_owners TO "<current_owner>";
   GRANT temp_table_owners TO "<databricks_group_name>";
   ```
4. Transfer ownership of the table to the temporary role:

   ```sql
   ALTER TABLE <target_table> OWNER TO temp_table_owners;
   ```
5. In your Lakebase project, click **Connect**, select the `<databricks_group_name>` role in the **Roles** drop-down, and click **Copy OAuth Token**.
6. Connect as the `<databricks_group_name>` role:

   ```bash
   export PGPASSWORD='<oauth_token>'
   psql -h <lakebase_hostname> -p 5432 \
     -d <database_name> \
     -U "<databricks_group_name>" \
     --set=sslmode=require
   ```
7. Transfer the table to the Azure Databricks group role:

   ```sql
   ALTER TABLE <target_table> OWNER TO "<databricks_group_name>";
   ```
8. Verify the transfer:

   ```text
   \dt
   ```

   The **Owner** column for `<target_table>` shows `<databricks_group_name>`.

## Transfer ownership of multiple objects

`REASSIGN OWNED` transfers all objects owned by a role, including tables, views, materialized views, sequences, functions, schemas, and types.

1. Connect as the `<current_owner>` role, then create a temporary shared ownership role:

   ```sql
   CREATE ROLE temp_table_owners NOLOGIN;
   ```
2. Grant schema permissions to the temporary role:

   ```sql
   GRANT USAGE, CREATE ON SCHEMA public TO temp_table_owners;
   ```
3. Grant membership in the temporary role to the current owner and the target group:

   ```sql
   GRANT temp_table_owners TO "<current_owner>";
   GRANT temp_table_owners TO "<databricks_group_name>";
   ```
4. Reassign all objects owned by the current owner to the temporary role:

   ```sql
   REASSIGN OWNED BY "<current_owner>" TO temp_table_owners;
   ```
5. In your Lakebase project, click **Connect**, select the `<databricks_group_name>` role in the **Roles** drop-down, and click **Copy OAuth Token**.
6. Connect as the `<databricks_group_name>` role:

   ```bash
   export PGPASSWORD='<oauth_token>'
   psql -h <lakebase_hostname> -p 5432 \
     -d <database_name> \
     -U "<databricks_group_name>" \
     --set=sslmode=require
   ```
7. Reassign all objects from the temporary role to the Azure Databricks group:

   ```sql
   REASSIGN OWNED BY temp_table_owners TO "<databricks_group_name>";
   ```

Note

`REASSIGN OWNED` has the following behavior:

- Runs in the current database context. Run it in each database where you must transfer ownership.
- Reassigns ownership only. It does not change existing GRANT permissions or default privileges.

## Additional resources

- [Manage database permissions](<manage_roles_permissions.md>)
- [Create Postgres roles](<postgres_roles/_index.md>)
- [About authentication](<authentication/_index.md>)
