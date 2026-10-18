---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_roles/03_Manage_password_connections"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage roles - Manage password connections

[← Create a role](<02_Create_a_role.md>) · [Reset a password →](<04_Reset_a_password.md>) · section 3/4 of [Manage roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Create, manage, and configure database Postgres roles in Lakebase Postgres projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Password connections are disabled by default for new Lakebase projects. Existing projects are not affected by this default.

To enable password connections, navigate to your project **Settings** > **Database connections** and check **Password (Native Postgres roles)**.

To disable password connections, navigate to your project **Settings** > **Database connections** and uncheck **Password (Native Postgres roles)**. Existing password roles are not deleted but cannot authenticate while password connections are disabled.

You can also control this per compute endpoint. In your branch's compute settings, select **Edit** > **Database connections** and check or uncheck **Password (Postgres roles)**.

![Database connections settings](<../../_media/database_connections_00ec01_89cc6a.png>)

Important

This is a behavior change. If you have automation scripts or CI pipelines that create new Lakebase projects and rely on native Postgres password connections, you must now explicitly enable password connections after project creation.

To enable or disable password connections programmatically:

### CLI

```bash
# Enable password connections
databricks postgres update-project projects/<project-id> spec.enable_pg_native_login \
  --json '{"spec": {"enable_pg_native_login": true}}'

# Disable password connections
databricks postgres update-project projects/<project-id> spec.enable_pg_native_login \
  --json '{"spec": {"enable_pg_native_login": false}}'
```

### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import FieldMask, Project, ProjectSpec

w = WorkspaceClient()

# Enable password connections
w.postgres.update_project(
    name="projects/<project-id>",
    project=Project(spec=ProjectSpec(enable_pg_native_login=True)),
    update_mask=FieldMask(field_mask=["spec.enable_pg_native_login"]),
).wait()

# Disable password connections
w.postgres.update_project(
    name="projects/<project-id>",
    project=Project(spec=ProjectSpec(enable_pg_native_login=False)),
    update_mask=FieldMask(field_mask=["spec.enable_pg_native_login"]),
).wait()
```

### curl

```bash
# Enable password connections
curl -X PATCH "https://${DATABRICKS_HOST}/api/2.0/postgres/projects/<project-id>?update_mask=spec.enable_pg_native_login" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"spec": {"enable_pg_native_login": true}}' | jq

# Disable password connections
curl -X PATCH "https://${DATABRICKS_HOST}/api/2.0/postgres/projects/<project-id>?update_mask=spec.enable_pg_native_login" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"spec": {"enable_pg_native_login": false}}' | jq
```

For authentication, see [About authentication](<../authentication/_index.md>).
