---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/25_database_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - database\_catalog

[← dashboard](<24_dashboard.md>) · [database\_instance →](<26_database_instance.md>) · section 25/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The database catalog resource allows you to define [database catalogs](https://docs.databricks.com/api/workspace/database/createdatabasecatalog) that correspond to database instances in a bundle. A database catalog is a Lakebase database that is registered as a Unity Catalog catalog.

Database catalogs are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.database\_catalogs](https://databricks.github.io/cli/python/databricks.bundles.database_catalogs.html).

For information about database catalogs, see [Register a database](<../../08_Lakebase_Postgres/register_uc/02_Register_a_database.md#register-a-database>).

*Added in Databricks CLI version 0.265.0*

```yaml
database_catalogs:
  <database_catalog-name>:
    <database_catalog-field-name>: <database_catalog-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `create_database_if_not_exists` | Boolean | Whether to create the database if it does not exist. *Added in Databricks CLI version 0.265.0* |
| `database_instance_name` | String | The name of the instance housing the database. *Added in Databricks CLI version 0.265.0* |
| `database_name` | String | The name of the database (in an instance) associated with the catalog. *Added in Databricks CLI version 0.265.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource, including the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.265.0* |
| `name` | String | The name of the catalog in Unity Catalog. *Added in Databricks CLI version 0.265.0* |

#### Example

The following example defines a [database instance](#database_instances) with a corresponding database catalog:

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
