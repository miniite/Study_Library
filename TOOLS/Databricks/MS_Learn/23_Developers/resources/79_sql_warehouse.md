---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/79_sql_warehouse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - sql\_warehouse

[← secret\_scope](<78_secret_scope.md>) · [synced\_database\_table →](<80_synced_database_table.md>) · section 79/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 79/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The SQL warehouse resource allows you to define a [SQL warehouse](https://docs.databricks.com/api/workspace/warehouses/create) in a bundle. For information about SQL warehouses, see [Data warehousing on Azure Databricks](<../../09_Data_warehousing/sql.md>).

SQL warehouses are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.sql\_warehouses](https://databricks.github.io/cli/python/databricks.bundles.sql_warehouses.html).

*Added in Databricks CLI version 0.260.0*

```yaml
sql_warehouses:
  <sql-warehouse-name>:
    <sql-warehouse-field-name>: <sql-warehouse-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `auto_stop_mins` | Integer | The amount of time in minutes that a SQL warehouse must be idle (for example, no RUNNING queries), before it is automatically stopped. Valid values are 0, which indicates no autostop, or greater than or equal to 10 (classic/pro) or 1 (serverless). The default is 120 (classic/pro) and 10 (serverless). *Added in Databricks CLI version 0.260.0* |
| `channel` | Map | The channel details. See [channel](#sql-warehouse-channel). *Added in Databricks CLI version 0.260.0* |
| `cluster_size` | String | The size of the clusters allocated for this warehouse. Increasing the size of a Spark cluster allows you to run larger queries on it. If you want to increase the number of concurrent queries, tune max\_num\_clusters. For supported values, see [cluster\_size](https://docs.databricks.com/api/workspace/warehouses/create#cluster_size). *Added in Databricks CLI version 0.260.0* |
| `creator_name` | String | The name of the user that created the warehouse. *Added in Databricks CLI version 0.260.0* |
| `enable_photon` | Boolean | Whether the warehouse should use Photon optimized clusters. Defaults to false. *Added in Databricks CLI version 0.260.0* |
| `enable_serverless_compute` | Boolean | Whether the warehouse should use serverless compute. *Added in Databricks CLI version 0.260.0* |
| `instance_profile_arn` | String | Deprecated. Instance profile used to pass IAM role to the cluster. *Added in Databricks CLI version 0.260.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `max_num_clusters` | Integer | The maximum number of clusters that the autoscaler will create to handle concurrent queries. Values must be less than or equal to 30 and greater than or equal to `min_num_clusters`. Defaults to min\_clusters if unset. *Added in Databricks CLI version 0.260.0* |
| `min_num_clusters` | Integer | The minimum number of available clusters that will be maintained for this SQL warehouse. Increasing this will ensure that a larger number of clusters are always running and therefore may reduce the cold start time for new queries. This is similar to reserved vs. revocable cores in a resource manager. Values must be greater than 0 and less than or equal to min(max\_num\_clusters, 30). Defaults to 1. *Added in Databricks CLI version 0.260.0* |
| `name` | String | The logical name for the cluster. The name must be unique within an org and less than 100 characters. *Added in Databricks CLI version 0.260.0* |
| `permissions` | Sequence | The permissions to apply to the warehouse. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 0.260.0* |
| `spot_instance_policy` | String | Whether to use spot instances. Valid values are `POLICY_UNSPECIFIED`, `COST_OPTIMIZED`, `RELIABILITY_OPTIMIZED`. The default is `COST_OPTIMIZED`. *Added in Databricks CLI version 0.260.0* |
| `tags` | Map | A set of custom tags for the warehouse. See [sql\_warehouse.tags](#sql-warehouse-tags). *Added in Databricks CLI version 0.260.0* |
| `warehouse_type` | String | The warehouse type. Valid values are `PRO` and `CLASSIC`. If you want to use serverless compute, set this field to `PRO` and also set the field `enable_serverless_compute` to `true`. *Added in Databricks CLI version 0.260.0* |

### sql\_warehouse.channel

**`Type: Map`**

The channel configuration for the SQL warehouse.

| Key | Type | Description |
| --- | --- | --- |
| `name` | String | The name of the channel. Valid values include `CHANNEL_NAME_CURRENT`, `CHANNEL_NAME_PREVIEW`, `CHANNEL_NAME_CUSTOM`. |
| `dbsql_version` | String | The DBSQL version for custom channels. |

### sql\_warehouse.tags

**`Type: Map`**

The custom tags for the SQL warehouse.

| Key | Type | Description |
| --- | --- | --- |
| `custom_tags` | Sequence | A set of key-value pairs that identify tags on all resources (for example, AWS instances and EBS volumes) associated with this SQL warehouse. The number of tags must be less than 45. |

#### Example

The following example defines a SQL warehouse:

```yaml
resources:
  sql_warehouses:
    my_sql_warehouse:
      name: my_sql_warehouse
      cluster_size: X-Large
      enable_serverless_compute: true
      max_num_clusters: 3
      min_num_clusters: 1
      auto_stop_mins: 60
      warehouse_type: PRO
      tags:
        custom_tags:
          - key: 'bizunit'
            value: 'commercial'
          - key: 'area'
            value: 'marketing'
```
