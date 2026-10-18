---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/71_postgres_role"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_role

[← postgres\_project](<70_postgres_project.md>) · [postgres\_snapshot\_schedule →](<72_postgres_snapshot_schedule.md>) · section 71/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 71/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres role resource allows you to define [Lakebase Postgres roles](https://docs.databricks.com/api/workspace/postgres/createrole) in a bundle. Each role is created on a [Lakebase Autoscaling branch](#postgres_branches).

*Added in Databricks CLI version 1.4.0*

```yaml
postgres_roles:
  <postgres_role-name>:
    <postgres_role-field-name>: <postgres_role-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | Map | The desired API-exposed Postgres role attributes to associate with the role. See [postgres\_role.attributes](#postgres_role-attributes). *Added in Databricks CLI version 1.4.0* |
| `auth_method` | String | How the role is authenticated when connecting to Postgres. If left unspecified, a meaningful authentication method is derived from the `identity_type`. Valid values are `NO_LOGIN`, `PG_PASSWORD_SCRAM_SHA_256`, `LAKEBASE_OAUTH_V1`. *Added in Databricks CLI version 1.4.0* |
| `identity_type` | String | The type of the Databricks managed identity that this role represents. Leave empty to create a regular Postgres role not associated with a Databricks identity. Valid values are `USER`, `SERVICE_PRINCIPAL`, `GROUP`. *Added in Databricks CLI version 1.4.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.4.0* |
| `membership_roles` | Sequence | Standard roles that this role is a member of. *Added in Databricks CLI version 1.4.0* |
| `parent` | String | Required. The branch where this role is created. Format: `projects/{project_id}/branches/{branch_id}`. *Added in Databricks CLI version 1.4.0* |
| `postgres_role` | String | The name of the Postgres role. Required when creating the role. To create a Postgres role backed by a managed Databricks identity, `postgres_role` must be one of the following:   - User email, for an `identity_type` of `USER`. - Application ID, for an `identity_type` of `SERVICE_PRINCIPAL`. - Group name, for an `identity_type` of `GROUP`.   *Added in Databricks CLI version 1.4.0* |
| `replace_existing` | Boolean | Whether to replace an existing role that has the same ID when deploying. *Added in Databricks CLI version 1.7.0* |
| `role_id` | String | Required. The user-specified role ID; becomes the final component of the role's resource name. Must be 4-63 characters, lowercase letters, numbers, and hyphens (RFC 1123). *Added in Databricks CLI version 1.4.0* |

### postgres\_role.attributes

**`Type: Map`**

The desired API-exposed Postgres role attributes to associate with the role.

*Added in Databricks CLI version 1.4.0*

| Key | Type | Description |
| --- | --- | --- |
| `bypassrls` | Boolean | Whether the role bypasses row-level security. |
| `createdb` | Boolean | Whether the role can create databases. |
| `createrole` | Boolean | Whether the role can create, alter, drop, comment on, and change the security label of other roles. |

#### Examples

```yaml
resources:
  postgres_projects:
    my_project:
      project_id: my-pg-proj
      display_name: 'Test Project for Role'
      pg_version: 16
      history_retention_duration: '604800s'

  postgres_branches:
    main:
      parent: ${resources.postgres_projects.my_project.id}
      branch_id: main
      no_expiry: true

  postgres_roles:
    my_role:
      parent: ${resources.postgres_branches.main.id}
      role_id: my-role
      postgres_role: app_role
      attributes:
        createdb: true
```
