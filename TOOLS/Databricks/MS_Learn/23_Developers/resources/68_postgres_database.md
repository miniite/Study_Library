---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/68_postgres_database"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_database

[← postgres\_catalog](<67_postgres_catalog.md>) · [postgres\_endpoint →](<69_postgres_endpoint.md>) · section 68/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 68/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres database resource allows you to define [Lakebase Postgres databases](https://docs.databricks.com/api/workspace/postgres/createdatabase) in a bundle. Each database is created on a [Lakebase Autoscaling branch](#postgres_branches).

*Added in Databricks CLI version 1.4.0*

```yaml
postgres_databases:
  <postgres_database-name>:
    <postgres_database-field-name>: <postgres_database-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `database_id` | String | Required. The ID to use for the database. This becomes the final component of the database's resource name. *Added in Databricks CLI version 1.4.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.4.0* |
| `parent` | String | Required. The branch where this database is created. Format: `projects/{project_id}/branches/{branch_id}`. *Added in Databricks CLI version 1.4.0* |
| `postgres_database` | String | The name of the Postgres database. *Added in Databricks CLI version 1.4.0* |
| `replace_existing` | Boolean | Whether to replace an existing database that has the same ID when deploying. *Added in Databricks CLI version 1.7.0* |
| `role` | String | Required on create. The resource name of the Postgres role that owns the database. Format: `projects/{project_id}/branches/{branch_id}/roles/{role_id}`. *Added in Databricks CLI version 1.4.0* |

#### Examples

```yaml
resources:
  postgres_projects:
    my_project:
      project_id: test-pg-proj
      display_name: 'Test Project for Database'
      pg_version: 16
      history_retention_duration: '604800s'

  postgres_branches:
    main:
      parent: ${resources.postgres_projects.my_project.id}
      branch_id: main
      no_expiry: true

  postgres_roles:
    owner:
      parent: ${resources.postgres_branches.main.id}
      role_id: app-owner
      postgres_role: app_owner

  postgres_databases:
    my_database:
      parent: ${resources.postgres_branches.main.id}
      database_id: my-database
      postgres_database: app_db
      # The live API requires `role`. Declare an explicit role so the bundle is
      # portable across users (the auto-created project-owner role's id is
      # derived from the creator's identity).
      role: ${resources.postgres_roles.owner.id}
```
