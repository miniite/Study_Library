---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/76_schema_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - schema (Unity Catalog)

[← registered\_model (Unity Catalog)](<75_registered_model_Unity_Catalog.md>) · [secret (Unity Catalog) →](<77_secret_Unity_Catalog.md>) · section 76/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 76/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The schema resource type allows you to define Unity Catalog [schemas](https://docs.databricks.com/api/workspace/schemas/create) for tables and other assets in your workflows and pipelines created as part of a bundle. A schema, different from other resource types, has the following limitations:

- The owner of a schema resource is always the deployment user, and cannot be changed. If `run_as` is specified in the bundle, it will be ignored by operations on the schema.
- Only fields supported by the corresponding [Schemas object create API](https://docs.databricks.com/api/workspace/schemas/create) are available for the schema resource. For example, `enable_predictive_optimization` is not supported as it is only available on the [update API](https://docs.databricks.com/api/workspace/schemas/update).

Schemas are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.schemas](https://databricks.github.io/cli/python/databricks.bundles.schemas.html).

```yaml
schemas:
  <schema-name>:
    <schema-field-name>: <schema-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `catalog_name` | String | The name of the parent catalog. |
| `comment` | String | A user-provided free-form text description. |
| `custom_max_retention_hours` | Integer | The custom maximum retention period, in hours, for the schema. *Added in Databricks CLI version 1.5.0* |
| `grants` | Sequence | The grants associated with the schema. See [grant](#grants). |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | The name of schema, relative to the parent catalog. |
| `properties` | Map | A map of key-value properties attached to the schema. |
| `storage_root` | String | The storage root URL for managed tables within the schema. |

#### Examples

The following example defines a pipeline with the resource key `my_pipeline` that creates a Unity Catalog schema with the key `my_schema` as the target. This example uses [substitutions](<../variables/01_Substitutions.md#substitutions>).

```yaml
resources:
  pipelines:
    my_pipeline:
      name: test-pipeline
      libraries:
        - notebook:
            path: ../src/nb.ipynb
        - file:
            path: ../src/range.sql
      development: true
      catalog: ${resources.schemas.my_schema.catalog_name}
      target: ${resources.schemas.my_schema.id}

  schemas:
    my_schema:
      name: test-schema
      catalog_name: main
      comment: This schema was created by Declarative Automation Bundles.
```

A top-level grants mapping is not supported by Declarative Automation Bundles, so if you want to set grants for a schema, define the grants for the schema within the `schemas` mapping. For more information about grants, see [Show, grant, and revoke privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>).

The following example defines a Unity Catalog schema with grants:

```yaml
resources:
  schemas:
    my_schema:
      name: test-schema
      grants:
        - principal: users
          privileges:
            - SELECT
        - principal: my_team
          privileges:
            - MANAGE
      catalog_name: main
```
