---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/28_external_location_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - external\_location (Unity Catalog)

[← experiment](<27_experiment.md>) · [genie\_space →](<29_genie_space.md>) · section 28/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The external location resource allows you to define [external locations](https://docs.databricks.com/api/workspace/externallocations/create) (Unity Catalog) in a bundle.

External locations are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.external\_locations](https://databricks.github.io/cli/python/databricks.bundles.external_locations.html).

Note

Using Declarative Automation Bundles to define external locations is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 0.289.0*

```yaml
external_locations:
  <external-location-name>:
    <external-location-field-name>: <external-location-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `comment` | String | A user-provided free-form text description of the external location. *Added in Databricks CLI version 0.289.0* |
| `credential_name` | String | Required. The name of the storage credential used with this location. *Added in Databricks CLI version 0.289.0* |
| `enable_file_events` | Boolean | Whether to enable file events on this external location. Defaults to `true`. The actual applied value may differ due to server-side defaults. Check `effective_enable_file_events` for the effective state. *Added in Databricks CLI version 0.289.0* |
| `encryption_details` | Map | Encryption options that apply to clients connecting to cloud storage. See [external\_location.encryption\_details](#external_location-encryption_details). *Added in Databricks CLI version 0.289.0* |
| `fallback` | Boolean | Indicates whether fallback mode is enabled for this external location. When fallback mode is enabled, the access to the location falls back to cluster credentials if Unity Catalog credentials are not sufficient. *Added in Databricks CLI version 0.289.0* |
| `file_event_queue` | Map | File event queue settings for this external location. If `enable_file_events` is not `false`, this key must be defined and have exactly one of the documented properties. See [external\_location.file\_event\_queue](#external_location-file_event_queue). *Added in Databricks CLI version 0.289.0* |
| `grants` | Sequence | The grants associated with the external location. See [grant](#grants). *Added in Databricks CLI version 0.289.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.289.0* |
| `name` | String | Required. The name of the external location. *Added in Databricks CLI version 0.289.0* |
| `read_only` | Boolean | Indicates whether the external location is read-only. *Added in Databricks CLI version 0.289.0* |
| `skip_validation` | Boolean | Skips validation of the storage credential associated with the external location. *Added in Databricks CLI version 0.289.0* |
| `url` | String | Required. Path URL of the external location. *Added in Databricks CLI version 0.289.0* |

### external\_location.encryption\_details

**`Type: Map`**

Encryption options that apply to clients connecting to cloud storage.

| Key | Type | Description |
| --- | --- | --- |
| `sse_encryption_details` | Map | Server-side encryption properties for clients communicating with Amazon S3. |

### external\_location.file\_event\_queue

**`Type: Map`**

File event queue settings for this external location.

| Key | Type | Description |
| --- | --- | --- |
| `managed_aqs` | Map | Managed Azure Queue Storage settings. |
| `managed_pubsub` | Map | Managed Google Cloud Pub/Sub settings. |
| `managed_sqs` | Map | Managed Amazon SQS settings. |
| `provided_aqs` | Map | User-provided Azure Queue Storage settings. |
| `provided_pubsub` | Map | User-provided Google Cloud Pub/Sub settings. |
| `provided_sqs` | Map | User-provided Amazon SQS settings. |

#### Example

```yaml
# databricks.yml
bundle:
  name: external-locations-example
  engine: direct # External locations require the direct deployment engine

resources:
  external_locations:
    my_external_location:
      name: my_external_location
      url: 's3://my-bucket/my-path'
      credential_name: my_storage_credential
      comment: 'External location created by Databricks Asset Bundles'
      grants:
        - principal: someone@example.com
          privileges:
            - CREATE_EXTERNAL_TABLE
            - READ_FILES
```
