---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/80_synced_database_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - synced\_database\_table

[← sql\_warehouse](<79_sql_warehouse.md>) · [vector\_search\_endpoint →](<81_vector_search_endpoint.md>) · section 80/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 80/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The synced database table resource allows you to define [Lakebase database tables](https://docs.databricks.com/api/workspace/database/createsynceddatabasetable) in a bundle.

Synced database tables are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.synced\_database\_tables](https://databricks.github.io/cli/python/databricks.bundles.synced_database_tables.html).

For information about synced database tables, see [Lakebase Provisioned](<../../08_Lakebase_Postgres/instances.md>).

*Added in Databricks CLI version 0.266.0*

```yaml
synced_database_tables:
  <synced_database_table-name>:
    <synced_database_table-field-name>: <synced_database_table-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `database_instance_name` | String | The name of the target database instance. This is required when creating synced database tables in standard catalogs. This is optional when creating synced database tables in registered catalogs; if specified in that case, the database instance name must match that of the registered catalog, or the request is rejected. *Added in Databricks CLI version 0.266.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `logical_database_name` | String | The name of the target Postgres database object (logical database) for this table. When creating a synced table in a registered Postgres catalog, the target Postgres database name is inferred to be that of the registered catalog. If this field is specified in that case, the Postgres database name must match that of the registered catalog, or the request is rejected. When creating a synced table in a standard catalog, this field is required, and specifying it allows targeting an arbitrary Postgres database. Note that this has implications for the `create_database_objects_if_missing` field in `spec`. *Added in Databricks CLI version 0.266.0* |
| `name` | String | Required. The full name of the table, in the form `catalog.schema.table`. *Added in Databricks CLI version 0.266.0* |
| `spec` | Map | The database table specification. See [synced database table specification](#synced_database_table-spec). *Added in Databricks CLI version 0.266.0* |

### synced\_database\_table.spec

**`Type: Map`**

The database table specification.

*Added in Databricks CLI version 0.266.0*

| Key | Type | Description |
| --- | --- | --- |
| `create_database_objects_if_missing` | Boolean | Whether to create the synced table's logical database and schema resources if they do not already exist. |
| `existing_pipeline_id` | String | The ID for an existing pipeline. If this is set, the synced table will be bin packed into the existing pipeline referenced. This avoids creating a new pipeline and allows sharing existing compute. In this case, the `scheduling_policy` of this synced table must match the scheduling policy of the existing pipeline. At most one of `existing_pipeline_id` and `new_pipeline_spec` should be defined. |
| `new_pipeline_spec` | Map | The specification for a new pipeline. See [new\_pipeline\_spec](#synced_database_table-spec-new_pipeline_spec). At most one of `existing_pipeline_id` and `new_pipeline_spec` should be defined. |
| `primary_key_columns` | Sequence | The list of column names that form the primary key. |
| `scheduling_policy` | String | The scheduling policy for syncing. Valid values include `SNAPSHOT`, `CONTINUOUS`, `TRIGGERED`. |
| `source_table_full_name` | String | The full name of the source table in the format `catalog.schema.table`. |
| `timeseries_key` | String | Time series key to de-duplicate rows with the same primary key. |

#### synced\_database\_table.spec.new\_pipeline\_spec

**`Type: Map`**

The specification for a new pipeline used by the synced database table.

| Key | Type | Description |
| --- | --- | --- |
| `budget_policy_id` | String | The ID of the budget policy to set on the newly created pipeline. |
| `storage_catalog` | String | The catalog for the pipeline to store intermediate files, such as checkpoints and event logs. This needs to be a standard catalog where the user has permissions to create Delta tables. |
| `storage_schema` | String | The schema for the pipeline to store intermediate files, such as checkpoints and event logs. This needs to be in the standard catalog where the user has permissions to create Delta tables. |

#### Examples

The following example defines a synced database table within a corresponding [database catalog](#database_catalogs):

```yaml
resources:
  database_instances:
    my_instance:
      name: my-instance
      capacity: CU_1
  database_catalogs:
    my_catalog:
      database_instance_name: my-instance
      database_name: 'my_database'
      name: my_catalog
      create_database_if_not_exists: true
  synced_database_tables:
    my_synced_table:
      name: ${resources.database_catalogs.my_catalog.name}.${resources.database_catalogs.my_catalog.database_name}.my_destination_table
      database_instance_name: ${resources.database_catalogs.my_catalog.database_instance_name}
      logical_database_name: ${resources.database_catalogs.my_catalog.database_name}
      spec:
        source_table_full_name: 'my_source_table'
        scheduling_policy: SNAPSHOT
        primary_key_columns:
          - my_pk_column
        new_pipeline_spec:
          storage_catalog: 'my_delta_catalog'
          storage_schema: 'my_delta_schema'
```

The following example defines a synced database table inside a standard catalog:

```yaml
resources:
  synced_database_tables:
    my_synced_table:
      name: 'my_standard_catalog.public.synced_table'
      # database_instance_name is required for synced tables created in standard catalogs.
      database_instance_name: 'my-database-instance'
      # logical_database_name is required for synced tables created in standard catalogs:
      logical_database_name: ${resources.database_catalogs.my_catalog.database_name}
      spec:
        source_table_full_name: 'source_catalog.schema.table'
        scheduling_policy: SNAPSHOT
        primary_key_columns:
          - my_pk_column
        create_database_objects_if_missing: true
        new_pipeline_spec:
          storage_catalog: 'my_delta_catalog'
          storage_schema: 'my_delta_schema'
```

This example creates a synced database table and customizes the pipeline schedule for it. It assumes you already have:

- A database instance named `my-database-instance`
- A standard catalog named `my_standard_catalog`
- A schema in the standard catalog named `default`
- A source delta table named `source_delta.schema.customer` with the primary key `c_custkey`

```yaml
resources:
  synced_database_tables:
    my_synced_table:
      name: 'my_standard_catalog.default.my_synced_table'
      database_instance_name: 'my-database-instance'
      logical_database_name: 'test_db'
      spec:
        source_table_full_name: 'source_delta.schema.customer'
        scheduling_policy: SNAPSHOT
        primary_key_columns:
          - c_custkey
        create_database_objects_if_missing: true
        new_pipeline_spec:
          storage_catalog: 'source_delta'
          storage_schema: 'schema'

  jobs:
    sync_pipeline_schedule_job:
      name: sync_pipeline_schedule_job
      description: 'Job to schedule synced database table pipeline.'
      tasks:
        - task_key: synced-table-pipeline
          pipeline_task:
            pipeline_id: ${resources.synced_database_tables.my_synced_table.data_synchronization_status.pipeline_id}
      schedule:
        quartz_cron_expression: '0 0 0 * * ?'
```
