---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/07_View_Postgres_roles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - View Postgres roles

[← Create Postgres roles - How native password roles are stored](<06_Create_Postgres_roles_How_native_p.md>) · [Update a role →](<08_Update_a_role.md>) · section 7/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### UI

To view all Postgres roles in your project, navigate to your branch's **Roles & Databases** tab in the Lakebase App. All roles created in the branch, with the exception of [System roles](#sys-roles), are listed. The **Auth type** column indicates whether each role uses OAuth or Password authentication.

![Roles list](<../../_media/roles_list_84baf9_b1d6e2.png>)

### PostgreSQL

**View all roles with `\du` command:**

You can view all Postgres roles, including [system roles](#sys-roles), using the `\du` meta-command from any Postgres client (such as `psql`) or the Lakebase SQL editor:

```sql
\du
                                      List of roles
          Role name          |                         Attributes
-----------------------------+------------------------------------------------------------
 cloud_admin                 | Superuser, Create role, Create DB, Replication, Bypass RLS
 my.user@databricks.com      | Create role, Create DB, Bypass RLS
 databricks_control_plane    | Superuser
 databricks_gateway          |
 databricks_monitor          |
 databricks_reader_12345     | Create role, Create DB, Replication, Bypass RLS
 databricks_replicator       | Replication
 databricks_superuser        | Create role, Create DB, Cannot login, Bypass RLS
 databricks_writer_12345     | Create role, Create DB, Replication, Bypass RLS
```

### Python SDK

**List all roles:**

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

roles = w.postgres.list_roles(parent="projects/my-project/branches/production")
for role in roles:
    print(f"{role.status.postgres_role} ({role.status.identity_type or 'PASSWORD'}): {role.name}")
```

**Get a specific role:**

```python
role = w.postgres.get_role(
    name="projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx"
)
print(role)
```

### CLI

**List all roles:**

```bash
databricks postgres list-roles projects/my-project/branches/production
```

**Get a specific role:**

```bash
databricks postgres get-role projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx
```

The output includes the `name` field (for example, `rol-xxxx-xxxxxxxxxx`) required for update and delete calls.

### curl

**List all roles:**

```bash
curl -X GET "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/roles" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

**Get a specific role:**

```bash
curl -X GET "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/roles/rol-xxxx-xxxxxxxxxx" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

The response includes the `name` field (for example, `rol-xxxx-xxxxxxxxxx`) required for update and delete calls.
