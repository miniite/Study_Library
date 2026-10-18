---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/09_Drop_a_Postgres_role"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Drop a Postgres role

[← Update a role](<08_Update_a_role.md>) · [Pre-created roles →](<10_Pre_created_roles.md>) · section 9/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can drop both Azure Databricks identity-based roles and built-in Postgres password roles.

### UI

1. Go to your branch's **Roles and Databases** tab in the Lakebase App.
2. Click the menu for the role you want to drop and select **Drop**.
3. In the confirmation dialog, optionally enable **Reassign owned objects**.

   A Postgres role cannot be dropped if it owns database objects such as tables, views, or schemas. When enabled, a **Reassign owned to** dropdown appears. Select the role to receive ownership of the objects before the drop. Objects that cannot be reassigned, such as grants to the role being dropped, are dropped automatically after reassignment completes. When disabled, the drop fails if the role owns any objects.
4. Click **Confirm**.

Dropping a role is permanent and cannot be undone.

### PostgreSQL

You can drop any Postgres role using standard Postgres commands. For details, see [the PostgreSQL documentation on dropping roles](https://www.postgresql.org/docs/current/role-removal.html).

**Drop a role:**

```sql
DROP ROLE role_name;
```

After a Azure Databricks identity-based role is dropped, that identity can no longer authenticate to Postgres using OAuth tokens until a new role is created.

### CLI

```bash
databricks postgres delete-role \
  projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx
```

If the role owns database objects, use `--reassign-owned-to` to transfer ownership to another role before deletion:

```bash
databricks postgres delete-role \
  projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx \
  --reassign-owned-to projects/my-project/branches/production/roles/rol-yyyy-yyyyyyyyyy
```

### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

operation = w.postgres.delete_role(
    name="projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx"
)
operation.wait()
```

### curl

```bash
curl -X DELETE "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```
