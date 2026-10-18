---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/04_Create_Postgres_roles_Create_a_nat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Create Postgres roles - Create a native Postgres password role

[← Create Postgres roles - Group-based authentication](<03_Create_Postgres_roles_Group_based.md>) · [Create Postgres roles - How to obtain a password →](<05_Create_Postgres_roles_How_to_obtai.md>) · section 4/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Password connections can be disabled at the project or compute level. See [Block password connections](<../manage_roles/_index.md>).

#### UI

1. In **Roles & Databases** > **Add role** > **Password** tab, enter a role name and optionally grant `databricks_superuser` or system attributes (`CREATEDB`, `CREATEROLE`, `BYPASSRLS`).
2. Copy the generated password and provide it securely to the user. It is not shown again.

![Add role — Password tab](<../../_media/add_role_password_06f496_0bbac8.png>)

#### SQL

```sql
CREATE ROLE role_name WITH LOGIN PASSWORD 'your_secure_password';
```

The password must have at least 12 characters with a mix of lowercase, uppercase, number, and symbol characters. User-defined passwords are validated at creation time to verify 60-bit entropy.

#### Python SDK

Omit `identity_type` to create a password role. The `create_role` operation returns a `Role` object with no password field. The SDK does not return the generated password. To obtain a usable password, see [How to obtain a password](#get-password).

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Role, RoleRoleSpec

w = WorkspaceClient()

operation = w.postgres.create_role(
    parent="projects/my-project/branches/production",
    role=Role(
        spec=RoleRoleSpec(
            postgres_role="my-app-role"
        )
    )
)
role = operation.wait()
print(f"Created role: {role.name}")
```

#### CLI

Omit `identity_type` to create a password role. The command returns a `Role` object with no password field. The CLI does not return the generated password. To obtain a usable password, see [How to obtain a password](#get-password).

```bash
databricks postgres create-role projects/my-project/branches/production \
  --role-id my-app-role \
  --json '{"spec": {"postgres_role": "my-app-role"}}'
```

The command waits for the operation to complete and returns the created role.

#### curl

Omit `identity_type` to create a password role. The endpoint returns a long-running operation. Poll until `done` is `true`. The operation result is a `Role` object with no password field. The API does not return the generated password. To obtain a usable password, see [How to obtain a password](#get-password).

```bash
curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/roles" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "postgres_role": "my-app-role"
    }
  }' | jq
```

Note

Native Postgres password roles support the built-in connection pooler. See [Use connection pooling](<../connection_pooling.md>).
