---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/73_postgres_synced_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_synced\_table

[← postgres\_snapshot\_schedule](<72_postgres_snapshot_schedule.md>) · [quality\_monitor (Unity Catalog) →](<74_quality_monitor_Unity_Catalog.md>) · section 73/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 73/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres synced table resource allows you to define [Lakebase Postgres synced tables](https://docs.databricks.com/api/workspace/postgres/createsyncedtable) in a bundle. Each synced table continuously replicates a Unity Catalog Delta source table into a Postgres table on a Lakebase Autoscaling instance.

*Added in Databricks CLI version 1.0.0*

```yaml
postgres_synced_tables:
  <postgres_synced_table-name>:
    <postgres_synced_table-field-name>: <postgres_synced_table-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `branch` | String | The Lakebase Autoscaling branch where the synced table is created. *Added in Databricks CLI version 1.0.0* |
| `create_database_objects_if_missing` | Boolean | Whether to create the synced table's logical database and schema resources if they do not already exist. *Added in Databricks CLI version 1.0.0* |
| `existing_pipeline_id` | String | The ID for an existing pipeline. If this is set, the synced table will be bin packed into the existing pipeline referenced. This avoids creating a new pipeline and allows sharing existing compute. In this case, the `scheduling_policy` of this synced table must match the scheduling policy of the existing pipeline. At most one of `existing_pipeline_id` and `new_pipeline_spec` should be defined. *Added in Databricks CLI version 1.0.0* |
| `extra_columns` | Sequence | The extra PostgreSQL columns to add to the synced table, beyond those replicated from the source table. *Added in Databricks CLI version 1.10.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.0.0* |
| `new_pipeline_spec` | Map | The specification for a new pipeline. See [postgres\_synced\_table.new\_pipeline\_spec](#postgres_synced_table-new_pipeline_spec). At most one of `existing_pipeline_id` and `new_pipeline_spec` should be defined. *Added in Databricks CLI version 1.0.0* |
| `postgres_database` | String | The name of the target Postgres database for the synced table. *Added in Databricks CLI version 1.0.0* |
| `primary_key_columns` | Sequence | The list of column names that form the primary key. *Added in Databricks CLI version 1.0.0* |
| `scheduling_policy` | String | Scheduling policy of the synced table's underlying pipeline. Valid values are `CONTINUOUS`, `TRIGGERED`, `SNAPSHOT`. *Added in Databricks CLI version 1.0.0* |
| `source_table_full_name` | String | The full name of the source table in the format `catalog.schema.table`. *Added in Databricks CLI version 1.0.0* |
| `synced_table_id` | String | Required. The ID to use for the synced table. *Added in Databricks CLI version 1.0.0* |
| `timeseries_key` | String | Time series key to de-duplicate rows with the same primary key. *Added in Databricks CLI version 1.0.0* |
| `type_overrides` | Sequence | Overrides the default Delta-to-PostgreSQL type mapping for specific columns. See [postgres\_synced\_table.type\_overrides](#postgres_synced_table-type_overrides). *Added in Databricks CLI version 1.5.0* |

### postgres\_synced\_table.new\_pipeline\_spec

**`Type: Map`**

The specification for a new pipeline used by the synced table.

*Added in Databricks CLI version 1.0.0*

| Key | Type | Description |
| --- | --- | --- |
| `budget_policy_id` | String | The budget policy to set on the newly created pipeline. |
| `storage_catalog` | String | The catalog for the pipeline to store intermediate files, such as checkpoints and event logs. This needs to be a standard catalog where the user has permissions to create Delta tables. |
| `storage_schema` | String | The schema for the pipeline to store intermediate files, such as checkpoints and event logs. This needs to be in the standard catalog where the user has permissions to create Delta tables. |

### postgres\_synced\_table.type\_overrides

**`Type: Sequence`**

Overrides the default Delta-to-PostgreSQL type mapping for a single column.

*Added in Databricks CLI version 1.5.0*

| Key | Type | Description |
| --- | --- | --- |
| `column_name` | String | Required. The name of the source column whose target PostgreSQL type should be overridden. *Added in Databricks CLI version 1.5.0* |
| `pg_type` | String | Required. The PostgreSQL-specific target type to use for the column. Valid values are `PG_SPECIFIC_TYPE_VECTOR`, `PG_SPECIFIC_TYPE_HALFVEC`, and `PG_SPECIFIC_TYPE_VARCHAR`. *Added in Databricks CLI version 1.5.0* |
| `size` | Integer | The size parameter for the target type, for types that take one, such as vector dimension or varchar length. Required when the chosen `pg_type` needs a size. *Added in Databricks CLI version 1.5.0* |

#### Example

```yaml
resources:
  schemas:
    pipeline_storage:
      name: test_pipeline_storage
      catalog_name: main
      comment: 'Pipeline storage for the synced-table test'

  postgres_projects:
    my_project:
      project_id: test-pg-proj
      display_name: 'Test Project for Synced Table'
      pg_version: 17

  postgres_catalogs:
    my_catalog:
      catalog_id: lakebase_test
      branch: ${resources.postgres_projects.my_project.id}/branches/production
      postgres_database: appdb
      create_database_if_missing: true

  postgres_synced_tables:
    my_table:
      synced_table_id: ${resources.postgres_catalogs.my_catalog.catalog_id}.public.trips_synced
      source_table_full_name: main.source_test.trips_source
      primary_key_columns: ['tpep_pickup_datetime']
      scheduling_policy: SNAPSHOT
      postgres_database: appdb
      branch: ${resources.postgres_projects.my_project.id}/branches/production
      create_database_objects_if_missing: true
      new_pipeline_spec:
        storage_catalog: ${resources.schemas.pipeline_storage.catalog_name}
        storage_schema: ${resources.schemas.pipeline_storage.name}
```
