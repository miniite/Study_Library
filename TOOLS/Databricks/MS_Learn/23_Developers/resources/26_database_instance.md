---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/26_database_instance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - database\_instance

[← database\_catalog](<25_database_catalog.md>) · [experiment →](<27_experiment.md>) · section 26/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The database instance resource allows you to define [database instances](https://docs.databricks.com/api/workspace/database/createdatabaseinstance) in a bundle. A Lakebase database instance manages storage and compute resources and provides the endpoints that users connect to.

Database instances are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.database\_instances](https://databricks.github.io/cli/python/databricks.bundles.database_instances.html).

Note

New database instances created by the `database_instances` resource are now created as Lakebase Autoscaling projects. See [Autoscaling by default](<../../08_Lakebase_Postgres/upgrade_to_autoscaling/_index.md>) for details. For new Lakebase work, we recommend using the `postgres_projects` resource instead.

Important

When you deploy a bundle with a database instance, the instance immediately starts running and is subject to pricing. See [Lakebase pricing](https://www.databricks.com/product/pricing/lakebase).

For information about database instances, see [Lakebase Provisioned](<../../08_Lakebase_Postgres/instances.md>).

*Added in Databricks CLI version 0.265.0*

```yaml
database_instances:
  <database_instance-name>:
    <database_instance-field-name>: <database_instance-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `capacity` | String | The sku of the instance. Valid values are `CU_1`, `CU_2`, `CU_4`, `CU_8`. *Added in Databricks CLI version 0.265.0* |
| `custom_tags` | Sequence | A list of key-value pairs that specify custom tags associated with the instance. *Added in Databricks CLI version 0.273.0* |
| `enable_pg_native_login` | Boolean | Whether the instance has PG native password login enabled. Defaults to `true`. *Added in Databricks CLI version 0.267.0* |
| `enable_readable_secondaries` | Boolean | Whether to enable secondaries to serve read-only traffic. Defaults to `false`. *Added in Databricks CLI version 0.265.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | The name of the instance. This is the unique identifier for the instance. *Added in Databricks CLI version 0.265.0* |
| `node_count` | Integer | The number of nodes in the instance, composed of 1 primary and 0 or more secondaries. Defaults to 1 primary and 0 secondaries. *Added in Databricks CLI version 0.265.0* |
| `parent_instance_ref` | Map | The reference of the parent instance. This is only available if the instance is child instance. See [parent instance](#database_instance-parent_instance_ref). *Added in Databricks CLI version 0.265.0* |
| `permissions` | Sequence | The database instance's permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.265.0* |
| `retention_window_in_days` | Integer | The retention window for the instance. This is the time window in days for which the historical data is retained. The default value is 7 days. Valid values are 2 to 35 days. *Added in Databricks CLI version 0.265.0* |
| `stopped` | Boolean | Whether the instance is stopped. *Added in Databricks CLI version 0.265.0* |
| `usage_policy_id` | String | The desired serverless usage policy to associate with the instance. *Added in Databricks CLI version 0.273.0* |

### database\_instance.parent\_instance\_ref

**`Type: Map`**

The reference of the parent instance. This is only available if the instance is
child instance.

| Key | Type | Description |
| --- | --- | --- |
| `branch_time` | String | Branch time of the ref database instance. For a parent ref instance, this is the point in time on the parent instance from which the instance was created. For a child ref instance, this is the point in time on the instance from which the child instance was created. |
| `lsn` | String | User-specified WAL LSN of the ref database instance. |
| `name` | String | Name of the ref database instance. |

#### Example

The following example defines a database instance with a corresponding [database catalog](#database_catalogs):

```yaml
resources:
  database_instances:
    my_instance:
      name: my-instance
      capacity: CU_1
  database_catalogs:
    my_catalog:
      database_instance_name: ${resources.database_instances.my_instance.name}
      name: example_catalog
      database_name: my_database
      create_database_if_not_exists: true
```

For an example bundle that demonstrates how to define a database instance and corresponding database catalog, see the [bundle-examples GitHub repository](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/database_with_catalog).
