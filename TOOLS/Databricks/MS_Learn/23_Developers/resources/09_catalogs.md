---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/09_catalogs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - catalogs

[← app - app.telemetry\_export\_destinations](<08_app_app_telemetry_export_destinati.md>) · [cluster →](<10_cluster.md>) · section 9/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The catalog resource allows you to define catalogs (Unity Catalog) in a bundle.

Catalogs are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.catalogs](https://databricks.github.io/cli/python/databricks.bundles.catalogs.html).

Note

Using Declarative Automation Bundles to define catalogs is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 0.287.0*

```yaml
catalogs:
  <catalog-name>:
    <catalog-field-name>: <catalog-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `comment` | String | A user-provided free-form text description of the catalog. *Added in Databricks CLI version 0.287.0* |
| `connection_name` | String | The name of the connection to an external data source. *Added in Databricks CLI version 0.287.0* |
| `custom_max_retention_hours` | Integer | The custom maximum retention period, in hours, for the catalog. *Added in Databricks CLI version 1.5.0* |
| `grants` | Sequence | The grants associated with the catalog. See [grant](#grants). *Added in Databricks CLI version 0.287.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.287.0* |
| `managed_encryption_settings` | Map | Control CMK encryption for managed catalog data. See [catalog.managed\_encryption\_settings](#catalog-managed_encryption_settings). *Added in Databricks CLI version 0.298.0* |
| `name` | String | Required. The name of the catalog. *Added in Databricks CLI version 0.287.0* |
| `options` | Object | A map of key-value properties attached to the securable. *Added in Databricks CLI version 0.287.0* |
| `properties` | Object | A map of key-value properties attached to the securable. *Added in Databricks CLI version 0.287.0* |
| `provider_name` | String | The name of the OpenSharing provider. An OpenSharing catalog is a catalog that is based on an OpenSharing share on a remote sharing server. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>). *Added in Databricks CLI version 0.287.0* |
| `share_name` | String | The name of the share under the share provider. *Added in Databricks CLI version 0.287.0* |
| `storage_root` | String | The storage root URL for managed tables within the catalog. *Added in Databricks CLI version 0.287.0* |

#### Example

```yaml
# databricks.yml
bundle:
  name: catalogs-example
  engine: direct # catalogs require the direct deployment engine

resources:
  catalogs:
    my_catalog:
      name: my_catalog
      comment: 'Catalog created by Declarative Automation Bundles'
      properties:
        purpose: 'Testing'
      grants:
        - principal: someone@example.com
          privileges:
            - USE_CATALOG
            - CREATE_SCHEMA

  schemas:
    my_schema:
      name: my_schema
      catalog_name: ${resources.catalogs.my_catalog.name}
      comment: 'Schema in custom catalog'
```

### catalog.managed\_encryption\_settings

**`Type: Map`**

Encryption settings for managed catalog data. Used to configure a customer-managed key (CMK).

*Added in Databricks CLI version 0.298.0*

| Key | Type | Description |
| --- | --- | --- |
| `azure_encryption_settings` | Map | Optional Azure settings — only required if an Azure CMK is used. *Added in Databricks CLI version 0.298.0* |
| `azure_key_vault_key_id` | String | The AKV URL in Azure, null otherwise. *Added in Databricks CLI version 0.298.0* |
| `customer_managed_key_id` | String | The CMK UUID in AWS and GCP, null otherwise. *Added in Databricks CLI version 0.298.0* |
