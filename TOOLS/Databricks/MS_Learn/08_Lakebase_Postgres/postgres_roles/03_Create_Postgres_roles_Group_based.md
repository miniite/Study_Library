---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/03_Create_Postgres_roles_Group_based"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Create Postgres roles - Group-based authentication

[← Create Postgres roles - Create an OAuth role for Azure Databricks identities](<02_Create_Postgres_roles_Create_an_OA.md>) · [Create Postgres roles - Create a native Postgres password role →](<04_Create_Postgres_roles_Create_a_nat.md>) · section 3/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a Postgres role for a Azure Databricks group, you enable group-based authentication. This allows any member of the Azure Databricks group to authenticate to Postgres using the group's role, simplifying permission management.

**How it works:**

1. Create a Postgres role for a Azure Databricks group.
2. Grant database permissions to the group role in Postgres. See [Manage permissions](<../manage_roles_permissions.md>).
3. Any direct or indirect member (user or service principal) of the Azure Databricks group can connect to Postgres using their individual OAuth token.
4. When connecting, the member authenticates as the group role and inherits all permissions you granted to that role.

**Authentication flow:**

When a group member connects, they specify the group's Postgres role name as the username and their own OAuth token as the password:

```bash
export PGPASSWORD='<OAuth token of a group member>'
export GROUP_ROLE_NAME='<pg-case-sensitive-group-role-name>'

psql -h $HOSTNAME -p 5432 -d databricks_postgres -U $GROUP_ROLE_NAME
```

**Important considerations:**

- **Group membership validation:** Group membership is validated only at authentication time. If a member is removed from the Azure Databricks group after establishing a connection, the connection remains active. New connection attempts from removed members are rejected.
- **Workspace scoping:** Only groups assigned to the same Azure Databricks workspace as the project are supported for group-based authentication. To learn how to assign groups to a workspace, see [Manage groups](<../../25_Administration/manage_groups/_index.md>).
- **Case sensitivity:** The group name used in `databricks_create_role()` must match the group name exactly as it appears in your Azure Databricks workspace, including case.
- **Permission management:** Managing permissions at the group level in Postgres is more efficient than managing individual user permissions. When you grant permissions to the group role, all current and future group members inherit those permissions automatically.
- **Identity renaming:** If a user's email or group display name changes in Azure Databricks, authentication and existing database grants break. Drop the old role, create a new one with the updated name, and update connection strings and grants.

Note

Role names cannot exceed 63 characters, and some names are not permitted. Learn more: [Manage roles](<../manage_roles/_index.md>)
