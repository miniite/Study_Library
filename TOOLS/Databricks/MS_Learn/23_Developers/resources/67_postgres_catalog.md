---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/67_postgres_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - postgres\_catalog

[← postgres\_branch](<66_postgres_branch.md>) · [postgres\_database →](<68_postgres_database.md>) · section 67/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 67/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**`Type: Map`**

The Postgres catalog resource allows you to define [Lakebase Postgres catalogs](https://docs.databricks.com/api/workspace/postgres/createcatalog) in a bundle. Each catalog binds a Unity Catalog catalog to a Postgres database on a [Lakebase Autoscaling branch](#postgres_branches).

*Added in Databricks CLI version 1.0.0*

```yaml
postgres_catalogs:
  <postgres_catalog-name>:
    <postgres_catalog-field-name>: <postgres_catalog-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `branch` | String | The Lakebase Autoscaling branch that backs the catalog. *Added in Databricks CLI version 1.0.0* |
| `catalog_id` | String | Required. The ID of the Unity Catalog catalog to bind to the Postgres database. *Added in Databricks CLI version 1.0.0* |
| `create_database_if_missing` | Boolean | Whether to create the Postgres database if it does not already exist. *Added in Databricks CLI version 1.0.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.0.0* |
| `postgres_database` | String | Required. The name of the Postgres database to bind to the catalog. *Added in Databricks CLI version 1.0.0* |

#### Example

```yaml
resources:
  postgres_projects:
    project:
      project_id: test-pg-project
      display_name: Test Postgres Project

  postgres_catalogs:
    catalog:
      catalog_id: test_catalog
      branch: ${resources.postgres_projects.project.name}/branches/production
      postgres_database: appdb
      create_database_if_missing: true
```
