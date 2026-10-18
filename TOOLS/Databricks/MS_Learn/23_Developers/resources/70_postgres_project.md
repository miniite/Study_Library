---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/70_postgres_project"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_project

[← postgres\_endpoint](<69_postgres_endpoint.md>) · [postgres\_role →](<71_postgres_role.md>) · section 70/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 70/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres project resource allows you to define [Lakebase Autoscaling Postgres database projects](https://docs.databricks.com/api/workspace/postgres/createproject) in a bundle. You must also define corresponding [Postgres branches](#postgres_branches) and [compute endpoints](#postgres_endpoints).

*Added in Databricks CLI version 0.287.0*

```yaml
postgres_projects:
  <postgres_project-name>:
    <postgres_project-field-name>: <postgres_project-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `budget_policy_id` | String | The budget policy ID for this project. |
| `custom_tags` | Sequence | Custom tags for this project. See [postgres\_project.custom\_tags](#postgres_project-custom_tags). |
| `default_branch` | String | The default branch for the project, in the format `projects/{project_id}/branches/{branch_id}`. |
| `default_endpoint_settings` | Map | A collection of settings for a compute endpoint. See [postgres\_project.default\_endpoint\_settings](#postgres_projects-default_endpoint_settings). *Added in Databricks CLI version 0.287.0* |
| `display_name` | String | Human-readable project name. Length should be between 1 and 256 characters. *Added in Databricks CLI version 0.287.0* |
| `enable_pg_native_login` | Boolean | Whether to enable native Postgres login for the project. *Added in Databricks CLI version 0.294.0* |
| `history_retention_duration` | String | The number of seconds to retain the shared history for point in time recovery for all branches in this project. Value should be between 0s and 2592000s (up to 30 days). *Added in Databricks CLI version 0.287.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.287.0* |
| `permissions` | Sequence | The permissions for the Postgres project. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.292.0* |
| `pg_version` | Integer | The major Postgres version number. Supported versions are 16 and 17. *Added in Databricks CLI version 0.287.0* |
| `project_id` | String | The ID to use for the Project. This becomes the final component of the project's resource name. The ID is required and must be 1-63 characters long, start with a lowercase letter, and contain only lowercase letters, numbers, and hyphens. For example, `my-app` becomes `projects/my-app`. *Added in Databricks CLI version 0.287.0* |
| `purge_on_delete` | Boolean | Whether to purge the project's data when it is deleted. *Added in Databricks CLI version 1.2.0* |

#### Example

```yaml
resources:
  postgres_projects:
    my_db:
      project_id: test-prod-app
      display_name: 'Production Database'
      pg_version: 17

  postgres_branches:
    main:
      parent: ${resources.postgres_projects.my_db.id}
      branch_id: main
      is_protected: false
      no_expiry: true

  postgres_endpoints:
    primary:
      parent: ${resources.postgres_branches.main.id}
      endpoint_id: primary
      endpoint_type: ENDPOINT_TYPE_READ_WRITE
      autoscaling_limit_min_cu: 0.5
      autoscaling_limit_max_cu: 4
```

### postgres\_project.custom\_tags

**`Type: Sequence`**

A list of custom tags for the project.

| Key | Type | Description |
| --- | --- | --- |
| `key` | String | The key of the custom tag. |
| `value` | String | The value of the custom tag. |

### postgres\_project.default\_endpoint\_settings

**`Type: Map`**

| Key | Type | Description |
| --- | --- | --- |
| `autoscaling_limit_max_cu` | Number | The maximum number of Compute Units. Minimum value is 0.5. |
| `autoscaling_limit_min_cu` | Number | The minimum number of Compute Units. Minimum value is 0.5. |
| `no_suspension` | Boolean | When set to true, explicitly disables automatic suspension (never suspend). Should be set to true when provided. Mutually exclusive with `suspend_timeout_duration`. |
| `pg_settings` | Map | A raw representation of Postgres settings. |
| `suspend_timeout_duration` | String | Duration of inactivity after which the compute endpoint is automatically suspended. If specified should be between 60s and 604800s (1 minute to 1 week). Mutually exclusive with `no_suspension`. |
