---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/05_Managing_roles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Managing roles

[← Manage computes](<04_Manage_computes.md>) · [Managing synced tables →](<06_Managing_synced_tables.md>) · section 5/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the CLI to create and manage Postgres roles for database access within a branch. For detailed guidance on role types and authentication, see [Create Postgres roles](<../postgres_roles/_index.md>).

### Create a role

Create a password-based role:

```bash
databricks postgres create-role projects/$PROJECT_ID/branches/$BRANCH_ID \
  --role-id my-app-role \
  --json '{"spec": {"postgres_role": "my-app-role"}}'
```

Create an OAuth role tied to a Azure Databricks identity:

```bash
# For a user:
databricks postgres create-role projects/$PROJECT_ID/branches/$BRANCH_ID \
  --role-id my-user-role \
  --json '{"spec": {"identity_type": "USER", "postgres_role": "user@example.com"}}'

# For a service principal:
databricks postgres create-role projects/$PROJECT_ID/branches/$BRANCH_ID \
  --role-id my-sp-role \
  --json '{"spec": {"identity_type": "SERVICE_PRINCIPAL", "postgres_role": "<sp-client-id>"}}'
```

### List and get roles

List all roles in a branch:

```bash
databricks postgres list-roles projects/$PROJECT_ID/branches/$BRANCH_ID
```

Get details about a specific role:

```bash
databricks postgres get-role projects/$PROJECT_ID/branches/$BRANCH_ID/roles/$ROLE_ID
```

The response includes the system-generated role resource name (for example, `rol-xxxx-xxxxxxxxxx`) required for update and delete calls.

### Update a role

Update a role using the update mask pattern. Pass the update mask as the second positional argument.

When updating `spec.attributes`, you must provide all three attribute fields — the API replaces the entire attributes object:

```bash
databricks postgres update-role \
  projects/$PROJECT_ID/branches/$BRANCH_ID/roles/$ROLE_ID \
  "spec.attributes" \
  --json '{"spec": {"attributes": {"createdb": true, "createrole": false, "bypassrls": false}}}'
```

### Delete a role

```bash
databricks postgres delete-role projects/$PROJECT_ID/branches/$BRANCH_ID/roles/$ROLE_ID
```

If the role owns database objects, use `--reassign-owned-to` to transfer ownership before deletion:

```bash
databricks postgres delete-role \
  projects/$PROJECT_ID/branches/$BRANCH_ID/roles/$ROLE_ID \
  --reassign-owned-to projects/$PROJECT_ID/branches/$BRANCH_ID/roles/$OTHER_ROLE_ID
```
