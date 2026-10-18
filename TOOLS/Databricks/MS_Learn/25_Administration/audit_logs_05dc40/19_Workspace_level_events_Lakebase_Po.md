---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/19_Workspace_level_events_Lakebase_Po"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Lakebase Postgres events

[← Workspace-level events - Lakebase Provisioned events](<18_Workspace_level_events_Lakebase_Pr.md>) · [Workspace-level events - Cloud storage metadata events →](<20_Workspace_level_events_Cloud_stora.md>) · section 19/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Lakebase Postgres](<../../08_Lakebase_Postgres/projects.md>), also known as Lakebase Autoscaling. If you are using Lakebase Provisioned, see [Lakebase Provisioned events](#database) instead.

These events are logged under the `service_name` of `postgres`.

#### API events compared to console events

The same operation produces a different audit event depending on whether it is performed through the REST API, SDK, CLI, or Terraform, or through the Databricks console. Both appear under `service_name = 'postgres'`, but they use different `action_name` values, and their `request_params` differ. Console-originated actions follow the console's internal resource path rather than the API operation name, and their `request_params` are limited to `http_method`, `http_path`, and `project_id` rather than the field lists documented below.

For example, creating a branch produces the following:

| Field | API, SDK, CLI, or Terraform | Databricks console |
| --- | --- | --- |
| `action_name` | `createBranch` | `createProjectBranchUI` |
| `request_params` | `parent`, `branch_id`, `branch.name`, `branch.uid`, and the other fields documented below | `http_method`, `http_path`, `project_id` |

The actions in the following table are the API `action_name` values. Not every action has a console equivalent: capabilities that are only configurable through the API, SDK, or Terraform, such as Unity Catalog catalog registration, synced tables, and change data feed (CDF) configuration, appear only under the action names documented below.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createProject` | A user creates a new Lakebase project. | - `project_id` - `project.name` - `project.uid` - `project.spec.pg_version` - `project.spec.default_branch` - `project.spec.budget_policy_id` - `project.spec.default_endpoint_settings.autoscaling_limit_max_cu` - `project.spec.default_endpoint_settings.autoscaling_limit_min_cu` - `project.spec.enable_pg_native_login` - `project.initial_branch_spec.is_protected` - `project.initial_database_spec.postgres_database` - `project.initial_endpoint_spec.autoscaling_limit_max_cu` - `project.initial_endpoint_spec.autoscaling_limit_min_cu` - `project.initial_endpoint_spec.group.enable_readable_secondaries` - `project.initial_endpoint_spec.group.max` - `project.initial_endpoint_spec.group.min` - `project.initial_role_spec.postgres_role` - `project.initial_role_spec.auth_method` - `project.initial_role_spec.identity_type` - `project.initial_role_spec.membership_roles` - `project.initial_role_spec.attributes.bypassrls` - `project.initial_role_spec.attributes.createdb` - `project.initial_role_spec.attributes.createrole` |
| `getProject` | A user queries for a Lakebase project. | - `name` |
| `updateProject` | A user updates a Lakebase project. | - `project.name` - `project.uid` - `project.spec.pg_version` - `project.spec.default_branch` - `project.spec.budget_policy_id` - `project.spec.default_endpoint_settings.autoscaling_limit_max_cu` - `project.spec.default_endpoint_settings.autoscaling_limit_min_cu` - `project.spec.enable_pg_native_login` - `project.initial_branch_spec.is_protected` - `project.initial_database_spec.postgres_database` - `project.initial_endpoint_spec.autoscaling_limit_max_cu` - `project.initial_endpoint_spec.autoscaling_limit_min_cu` - `project.initial_endpoint_spec.group.enable_readable_secondaries` - `project.initial_endpoint_spec.group.max` - `project.initial_endpoint_spec.group.min` - `project.initial_role_spec.postgres_role` - `project.initial_role_spec.auth_method` - `project.initial_role_spec.identity_type` - `project.initial_role_spec.membership_roles` - `project.initial_role_spec.attributes.bypassrls` - `project.initial_role_spec.attributes.createdb` - `project.initial_role_spec.attributes.createrole` |
| `deleteProject` | A user deletes a Lakebase project. | - `name` - `purge` |
| `undeleteProject` | A user restores a soft-deleted Lakebase project. | - `name` |
| `listProjects` | A user queries for all Lakebase projects. | none |
| `createBranch` | A user creates a new branch in a Lakebase project. When `source_snapshot` is set, the branch is restored from a snapshot. | - `parent` - `branch_id` - `replace_existing` - `branch.name` - `branch.uid` - `branch.spec.is_protected` - `branch.spec.source_branch` - `branch.spec.source_branch_lsn` - `branch.spec.source_snapshot` - `branch.spec.no_expiry` - `branch.branch_id` |
| `getBranch` | A user queries for a branch. | - `name` |
| `updateBranch` | A user updates a branch. | - `branch.name` - `branch.parent` - `branch.uid` - `branch.spec.is_protected` - `branch.spec.source_branch` - `branch.spec.source_branch_lsn` |
| `deleteBranch` | A user deletes a branch. | - `name` - `purge` - `allow_missing` |
| `listBranches` | A user queries for all branches in a project. | - `parent` |
| `createSnapshot` | A user creates a snapshot of a branch in a Lakebase project. | - `parent` - `snapshot_id` - `snapshot.name` - `snapshot.snapshot_id` - `snapshot.spec.source_branch` - `snapshot.spec.source_branch_lsn` - `snapshot.spec.no_expiry` - `snapshot.uid` |
| `getSnapshot` | A user queries for a snapshot. | - `name` |
| `listSnapshots` | A user queries for all snapshots in a project. | - `parent` |
| `deleteSnapshot` | A user deletes a snapshot. | - `name` |
| `getSnapshotSchedule` | A user queries for the snapshot schedule of a branch in a Lakebase project. | - `name` |
| `updateSnapshotSchedule` | A user updates the snapshot schedule of a branch in a Lakebase project. | - `snapshot_schedule.name` - `snapshot_schedule.schedule.daily_schedule.hour` - `snapshot_schedule.schedule.monthly_schedule.day` - `snapshot_schedule.schedule.monthly_schedule.hour` - `snapshot_schedule.schedule.weekly_schedule.day_of_week` - `snapshot_schedule.schedule.weekly_schedule.hour` |
| `createEndpoint` | A user creates a compute endpoint for a branch. | - `parent` - `endpoint_id` - `replace_existing` - `endpoint.name` - `endpoint.uid` - `endpoint.spec.endpoint_type` - `endpoint.spec.autoscaling_limit_max_cu` - `endpoint.spec.autoscaling_limit_min_cu` - `endpoint.spec.disabled` - `endpoint.spec.group.enable_readable_secondaries` - `endpoint.spec.group.max` - `endpoint.spec.group.min` |
| `getEndpoint` | A user queries for a compute endpoint. | - `name` |
| `updateEndpoint` | A user updates a compute endpoint. | - `endpoint.name` - `endpoint.uid` - `endpoint.spec.endpoint_type` - `endpoint.spec.autoscaling_limit_max_cu` - `endpoint.spec.autoscaling_limit_min_cu` - `endpoint.spec.disabled` - `endpoint.spec.group.enable_readable_secondaries` - `endpoint.spec.group.max` - `endpoint.spec.group.min` |
| `deleteEndpoint` | A user deletes a compute endpoint. | - `name` |
| `listEndpoints` | A user queries for all compute endpoints in a branch. | - `parent` |
| `createRole` | A user creates a new PostgreSQL role. | - `parent` - `role_id` - `replace_existing` - `role.name` - `role.spec.postgres_role` - `role.spec.auth_method` - `role.spec.identity_type` - `role.spec.membership_roles` - `role.spec.attributes.bypassrls` - `role.spec.attributes.createdb` - `role.spec.attributes.createrole` |
| `getRole` | A user queries for a PostgreSQL role. | - `name` |
| `updateRole` | A user updates a PostgreSQL role. | - `role.name` - `role.parent` - `role.spec.postgres_role` - `role.spec.auth_method` - `role.spec.identity_type` - `role.spec.membership_roles` - `role.spec.attributes.bypassrls` - `role.spec.attributes.createdb` - `role.spec.attributes.createrole` |
| `deleteRole` | A user deletes a PostgreSQL role. | - `name` - `reassign_owned_to` |
| `listRoles` | A user queries for all PostgreSQL roles in a branch. | - `parent` |
| `createDatabase` | A user creates a new logical PostgreSQL database. | - `parent` - `database_id` - `replace_existing` - `database.name` - `database.spec.postgres_database` - `database.spec.role` |
| `getDatabase` | A user queries for a logical PostgreSQL database. | - `name` |
| `updateDatabase` | A user updates a logical PostgreSQL database. | - `database.name` - `database.parent` - `database.spec.postgres_database` - `database.spec.role` |
| `deleteDatabase` | A user deletes a logical PostgreSQL database. | - `name` |
| `listDatabases` | A user queries for all logical PostgreSQL databases in a branch. | - `parent` |
| `getOperation` | A user queries for the status of a long-running operation. | none |
| `createCatalog` | A user creates a Unity Catalog entry for a Lakebase database. | - `catalog_id` - `catalog.name` - `catalog.uid` - `catalog.spec.branch` - `catalog.spec.postgres_database` - `catalog.spec.create_database_if_missing` |
| `getCatalog` | A user queries for a catalog entry. | - `name` |
| `deleteCatalog` | A user removes a catalog entry. | - `name` |
| `generateDatabaseCredential` | A user generates short-lived credentials for database access. | - `endpoint` - `claims.permission_set` - `claims.resources.table_name` - `group_name` |
| `createSyncedTable` | A user creates a synced table that replicates a Unity Catalog table into a Lakebase database. | - `synced_table_id` - `synced_table.name` - `synced_table.uid` - `synced_table.spec.branch` - `synced_table.spec.source_table_full_name` - `synced_table.spec.primary_key_columns` - `synced_table.spec.postgres_database` - `synced_table.spec.scheduling_policy` - `synced_table.spec.create_database_objects_if_missing` - `synced_table.spec.accelerated_sync` - `synced_table.spec.existing_pipeline_id` - `synced_table.spec.extra_columns.column_name` - `synced_table.spec.extra_columns.compute` - `synced_table.spec.extra_columns.maintenance` - `synced_table.spec.extra_columns.column_type` - `synced_table.spec.extra_index_definitions.creation_point` - `synced_table.spec.extra_index_definitions.definition` - `synced_table.spec.extra_index_definitions.name` - `synced_table.spec.new_pipeline_spec.pipeline_channel` - `synced_table.spec.new_pipeline_spec.budget_policy_id` - `synced_table.spec.new_pipeline_spec.storage_catalog` - `synced_table.spec.new_pipeline_spec.storage_schema` - `synced_table.spec.timeseries_key` - `synced_table.spec.type_overrides.column_name` - `synced_table.spec.type_overrides.pg_type` - `synced_table.spec.type_overrides.size` |
| `getSyncedTable` | A user queries for a synced table. | - `name` |
| `deleteSyncedTable` | A user deletes a synced table. | - `name` |
| `createCdfConfig` | A user creates a Lakebase CDF configuration to stream changes from a PostgreSQL schema to Unity Catalog. | - `parent` - `cdf_config_id` - `cdf_config.name` - `cdf_config.cdf_config_id` - `cdf_config.postgres_schema` - `cdf_config.catalog` - `cdf_config.schema` |
| `getCdfConfig` | A user queries for a CDF configuration. | - `name` |
| `listCdfConfigs` | A user queries for all CDF configurations in a branch. | - `parent` |
| `deleteCdfConfig` | A user deletes a CDF configuration. | - `name` - `force` |
| `getCdfStatus` | A user queries for the replication status of a CDF configuration. | - `name` |
| `listCdfStatuses` | A user queries for the replication status of all CDF configurations in a branch. | - `parent` |
