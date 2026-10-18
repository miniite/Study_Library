---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/02_Create_Postgres_roles_Create_an_OA"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Create Postgres roles - Create an OAuth role for Azure Databricks identities

[← Create Postgres roles](<01_Create_Postgres_roles.md>) · [Create Postgres roles - Group-based authentication →](<03_Create_Postgres_roles_Group_based.md>) · section 2/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To allow Azure Databricks identities (users, service principals, or groups) to connect using OAuth tokens, create an OAuth role using the Lakebase UI, the `databricks_auth` extension with SQL, or the REST API.

For detailed instructions on obtaining OAuth tokens, see [Obtain an OAuth token in a user-to-machine flow](<../authentication/_index.md>) and [Obtain an OAuth token in a machine-to-machine flow](<../authentication/_index.md>).

#### UI

1. In **Roles & Databases** > **Add role** > **OAuth** tab, select the user, service principal, or group to grant database access to.
2. After creating the role, grant appropriate database privileges. Learn how: [Manage permissions](<../manage_roles_permissions.md>)

![Add role — OAuth tab](<../../_media/add_role_oauth_8e3776_ba2cf6.png>)

#### SQL

**Prerequisites:**

- You must have `CREATE` and `CREATE ROLE` permissions on the database
- You must be authenticated as a Azure Databricks identity with a valid OAuth token
- Native Postgres authenticated sessions cannot create OAuth roles

1. Create the `databricks_auth` extension. Each Postgres database must have its own extension.

   ```sql
   CREATE EXTENSION IF NOT EXISTS databricks_auth;
   ```
2. Use the `databricks_create_role` function to create a Postgres role for the Azure Databricks identity:

   ```sql
   SELECT databricks_create_role('identity_name', 'identity_type');
   ```

   **For a Azure Databricks user:**

   ```sql
   SELECT databricks_create_role('myuser@databricks.com', 'USER');
   ```

   **For a Azure Databricks service principal:**

   ```sql
   SELECT databricks_create_role('8c01cfb1-62c9-4a09-88a8-e195f4b01b08', 'SERVICE_PRINCIPAL');
   ```

   **For a Azure Databricks group:**

   ```sql
   SELECT databricks_create_role('My Group Name', 'GROUP');
   ```

   The group name is case-sensitive and must match exactly as it appears in your Azure Databricks workspace. When you create a Postgres role for a group, any direct or indirect member (user or service principal) of that Databricks group can authenticate to Postgres as the group role using their individual OAuth token. This group-level permission model lets you manage permissions in Postgres instead of maintaining permissions for individual users.
3. Grant database permissions to the newly created role.

The `databricks_create_role()` function creates a Postgres role with `LOGIN` permission only. After creating the role, you must grant the appropriate database privileges and permissions on the specific databases, schemas, or tables the user needs to access. Learn how: [Manage permissions](<../manage_roles_permissions.md>)

#### Python SDK

Set `identity_type` to `USER`, `SERVICE_PRINCIPAL`, or `GROUP`. Set `postgres_role` to the identity's email address, application ID (UUID), or group display name respectively. This value becomes the Postgres role name and is what you use in connection strings and `GRANT` statements.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Role, RoleIdentityType, RoleRoleSpec

w = WorkspaceClient()

operation = w.postgres.create_role(
    parent="projects/my-project/branches/production",
    role=Role(
        spec=RoleRoleSpec(
            identity_type=RoleIdentityType.USER,
            postgres_role="user@example.com"
        )
    )
)
role = operation.wait()
print(f"Created role: {role.name}")
```

After creating the role, grant appropriate database privileges. Learn how: [Manage permissions](<../manage_roles_permissions.md>)

#### CLI

Set `identity_type` to `USER`, `SERVICE_PRINCIPAL`, or `GROUP`. Set `postgres_role` to the identity's email address, application ID (UUID), or group display name respectively. This value becomes the Postgres role name and is what you use in connection strings and `GRANT` statements.

**For a Azure Databricks user:**

```bash
databricks postgres create-role projects/my-project/branches/production \
  --role-id my-user-role \
  --json '{"spec": {"identity_type": "USER", "postgres_role": "user@example.com"}}'
```

**For a Azure Databricks service principal:**

```bash
databricks postgres create-role projects/my-project/branches/production \
  --role-id my-sp-role \
  --json '{"spec": {"identity_type": "SERVICE_PRINCIPAL", "postgres_role": "8c01cfb1-62c9-4a09-88a8-e195f4b01b08"}}'
```

**For a Azure Databricks group:**

```bash
databricks postgres create-role projects/my-project/branches/production \
  --role-id my-group-role \
  --json '{"spec": {"identity_type": "GROUP", "postgres_role": "My Group Name"}}'
```

The command waits for the operation to complete and returns the created role. Use `--no-wait` to return immediately and poll separately with `databricks postgres get-operation`.

After creating the role, grant appropriate database privileges. Learn how: [Manage permissions](<../manage_roles_permissions.md>)

#### curl

Set `identity_type` to `USER`, `SERVICE_PRINCIPAL`, or `GROUP`. Set `postgres_role` to the identity's email address, application ID (UUID), or group display name respectively. This value becomes the Postgres role name and is what you use in connection strings and `GRANT` statements.

```bash
curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/roles" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "identity_type": "USER",
      "postgres_role": "user@example.com"
    }
  }' | jq
```

The endpoint returns a long-running operation. Poll until `done` is `true`, then use the role's `name` field for subsequent API calls. See [Long-running operations](<../api_usage/_index.md>).

After creating the role, grant appropriate database privileges. Learn how: [Manage permissions](<../manage_roles_permissions.md>)
