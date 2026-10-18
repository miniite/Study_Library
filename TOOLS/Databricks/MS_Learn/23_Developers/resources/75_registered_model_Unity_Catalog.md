---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/75_registered_model_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - registered\_model (Unity Catalog)

[← quality\_monitor (Unity Catalog)](<74_quality_monitor_Unity_Catalog.md>) · [schema (Unity Catalog) →](<76_schema_Unity_Catalog.md>) · section 75/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 75/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The registered model resource allows you to define models in Unity Catalog. For information about Unity Catalog [registered models](https://docs.databricks.com/api/workspace/registeredmodels/create), see [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).

Registered models are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.registered\_models](https://databricks.github.io/cli/python/databricks.bundles.registered_models.html).

```yaml
registered_models:
  <registered_model-name>:
    <registered_model-field-name>: <registered_model-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `aliases` | Sequence | List of aliases associated with the registered model. See [registered\_model.aliases](#registered_model-aliases). *Added in Databricks CLI version 0.273.0* |
| `catalog_name` | String | The name of the catalog where the schema and the registered model reside. |
| `comment` | String | The comment attached to the registered model. |
| `created_at` | Integer | Creation timestamp of the registered model in milliseconds since the Unix epoch. *Added in Databricks CLI version 0.273.0* |
| `created_by` | String | The identifier of the user who created the registered model. *Added in Databricks CLI version 0.273.0* |
| `full_name` | String | The three-level (fully qualified) name of the registered model. *Added in Databricks CLI version 0.273.0* |
| `grants` | Sequence | The grants associated with the registered model. See [grant](#grants). |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `metastore_id` | String | The unique identifier of the metastore. *Added in Databricks CLI version 0.273.0* |
| `name` | String | The name of the registered model. |
| `owner` | String | The identifier of the user who owns the registered model. *Added in Databricks CLI version 0.273.0* |
| `schema_name` | String | The name of the schema where the registered model resides. |
| `storage_location` | String | The storage location on the cloud under which model version data files are stored. |
| `updated_at` | String | Last-update timestamp of the registered model in milliseconds since the Unix epoch. *Added in Databricks CLI version 0.273.0* |
| `updated_by` | String | The identifier of the user who updated the registered model last time. *Added in Databricks CLI version 0.273.0* |

### registered\_model.aliases

**`Type: Sequence`**

A list of aliases associated with the registered model.

Each item in the list is an `Alias`:

| Key | Type | Description |
| --- | --- | --- |
| `alias_name` | String | Name of the alias, e.g. 'champion' or 'latest\_stable' |
| `catalog_name` | String | The name of the catalog containing the model version |
| `id` | String | The unique identifier of the alias |
| `model_name` | String | The name of the parent registered model of the model version, relative to parent schema |
| `schema_name` | String | The name of the schema containing the model version, relative to parent catalog |
| `version_num` | Integer | Integer version number of the model version to which this alias points. |

#### Example

The following example defines a registered model in Unity Catalog:

```yaml
resources:
  registered_models:
    model:
      name: my_model
      catalog_name: ${bundle.target}
      schema_name: mlops_schema
      comment: Registered model in Unity Catalog for ${bundle.target} deployment target
      grants:
        - privileges:
            - EXECUTE
          principal: account users
```
