---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/05_Create_Postgres_roles_How_to_obtai"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Create Postgres roles - How to obtain a password

[← Create Postgres roles - Create a native Postgres password role](<04_Create_Postgres_roles_Create_a_nat.md>) · [Create Postgres roles - How native password roles are stored →](<06_Create_Postgres_roles_How_native_p.md>) · section 5/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Python SDK, REST API, and CLI create-role operations do not return the generated password. Use one of the following methods to obtain a password for a native Postgres password role:

- **Set your own password at creation time with SQL:** Run `CREATE ROLE role_name WITH LOGIN PASSWORD 'your_secure_password';` on an OAuth SQL connection. This requires the `CREATEROLE` privilege. See the SQL tab under [Create a native Postgres password role](#create-native).
- **Reset the password in the UI:** For a role created with the Python SDK, REST API, CLI, or Terraform, use the **Reset password** flow in the Lakebase App to generate a new password. See [Reset a password](<../manage_roles/_index.md>).

Note

Roles created with the Python SDK, REST API, or Terraform are owned by an internal control-plane role. Customer principals cannot change these roles' passwords with SQL, because Postgres 16 requires the `ADMIN` option on the role to alter its password. Use the UI **Reset password** flow instead.
