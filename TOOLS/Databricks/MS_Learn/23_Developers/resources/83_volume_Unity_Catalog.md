---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/83_volume_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - volume (Unity Catalog)

[← vector\_search\_index](<82_vector_search_index.md>) · [Common objects →](<84_Common_objects.md>) · section 83/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 83/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The volume resource type allows you to define and create Unity Catalog [volumes](https://docs.databricks.com/api/workspace/volumes/create) as part of a bundle. When deploying a bundle with a volume defined, note that:

- A volume cannot be referenced in the `artifact_path` for the bundle until it exists in the workspace. Hence, if you want to use Declarative Automation Bundles to create the volume, you must first define the volume in the bundle, deploy it to create the volume, then reference it in the `artifact_path` in subsequent deployments.
- Volumes in the bundle are not prepended with the `dev_${workspace.current_user.short_name}` prefix when the deployment target has `mode: development` configured. However, you can manually configure this prefix. See [Custom presets](<../deployment_modes.md#custom-presets>).

Volumes are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.volumes](https://databricks.github.io/cli/python/databricks.bundles.volumes.html).

*Added in Databricks CLI version 0.236.0*

```yaml
volumes:
  <volume-name>:
    <volume-field-name>: <volume-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `catalog_name` | String | The name of the catalog of the schema and volume. *Added in Databricks CLI version 0.236.0* |
| `comment` | String | The comment attached to the volume. *Added in Databricks CLI version 0.236.0* |
| `grants` | Sequence | The grants associated with the volume. See [grant](#grants). *Added in Databricks CLI version 0.236.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | The name of the volume. *Added in Databricks CLI version 0.236.0* |
| `schema_name` | String | The name of the schema where the volume is. *Added in Databricks CLI version 0.236.0* |
| `storage_location` | String | The storage location on the cloud. *Added in Databricks CLI version 0.236.0* |
| `volume_type` | String | The volume type, either `EXTERNAL` or `MANAGED`. An external volume is located in the specified external location. A managed volume is located in the default location which is specified by the parent schema, or the parent catalog, or the metastore. See [Managed versus external volumes](<../../06_Data_guides/volumes/_index.md>). |

#### Example

The following example creates a Unity Catalog volume with the key `my_volume_id`:

```yaml
resources:
  volumes:
    my_volume_id:
      catalog_name: main
      name: my_volume
      schema_name: my_schema
```

For an example bundle that runs a job that writes to a file in Unity Catalog volume, see the [bundle-examples GitHub repository](https://github.com/databricks/bundle-examples/tree/main/knowledge_base/write_from_job_to_volume).
