---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/58_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - pipeline

[← model\_serving\_endpoint](<57_model_serving_endpoint.md>) · [pipeline - pipeline.deployment →](<59_pipeline_pipeline_deployment.md>) · section 58/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 58/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The pipeline resource allows you to create [pipelines](https://docs.databricks.com/api/workspace/pipelines/create).

Pipelines are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.pipelines](https://databricks.github.io/cli/python/databricks.bundles.pipelines.html).

For information about pipelines, see [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>). For a tutorial that uses the Declarative Automation Bundles template to create a pipeline, see [Develop pipelines with Declarative Automation Bundles](<../pipelines_tutorial/_index.md>).

```yaml
pipelines:
  <pipeline-name>:
    <pipeline-field-name>: <pipeline-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `allow_duplicate_names` | Boolean | If false, deployment will fail if name conflicts with that of another pipeline. *Added in Databricks CLI version 0.261.0* |
| `budget_policy_id` | String | Budget policy of this pipeline. *Added in Databricks CLI version 0.230.0* |
| `cascade_on_destroy` | Boolean | Whether destroying the pipeline also deletes its datasets (materialized views, streaming tables, and views). When unset, the server default applies. Set to `false` to retain the datasets on destroy. Supported with the direct deployment engine. *Added in Databricks CLI version 1.12.0* |
| `catalog` | String | A catalog in Unity Catalog to publish data from this pipeline to. If `target` is specified, tables in this pipeline are published to a `target` schema inside `catalog` (for example, `catalog`.`target`.`table`). If `target` is not specified, no data is published to Unity Catalog. |
| `channel` | String | The Lakeflow pipelines Release Channel that specifies which version of Lakeflow pipelines to use. |
| `clusters` | Sequence | The cluster settings for this pipeline deployment. See [cluster](#clusters). |
| `configuration` | Map | The configuration for this pipeline execution. |
| `deployment` | Map | Deployment type of this pipeline. See [deployment](#pipeline-deployment). |
| `dry_run` | Boolean | Whether the pipeline is a dry run pipeline. |
| `edition` | String | The pipeline product edition. |
| `environment` | Map | The environment specification for this pipeline used to install dependencies on serverless compute. See [environment](#pipeline-environment). This key is only supported in Databricks CLI version 0.258 and above. *Added in Databricks CLI version 0.257.0* |
| `event_log` | Map | The event log configuration for this pipeline. See [event\_log](#pipeline-event_log). *Added in Databricks CLI version 0.246.0* |
| `filters` | Map | The filters that determine which pipeline packages to include in the deployed graph. See [filters](#pipeline-filters). |
| `gateway_definition` | Map | The configuration for a gateway pipeline. These settings cannot be used with the `ingestion_definition` settings. |
| `id` | String | Unique identifier for this pipeline. |
| `ingestion_definition` | Map | The configuration for a managed ingestion pipeline. These settings cannot be used with the `libraries`, `schema`, `target`, or `catalog` settings. See [ingestion\_definition](#pipeline-ingestion_definition). |
| `libraries` | Sequence | A list of libraries or code needed by this deployment. See [pipeline.libraries](#pipeline-libraries). |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | A friendly name for this pipeline. |
| `notifications` | Sequence | The notification settings for this pipeline. See [notifications](#pipeline-notifications). |
| `parameters` | Map | The default parameters to use for pipeline execution, where each key is the name of the parameter and the value is the parameter value. The maximum total size is 10k characters in JSON format. |
| `permissions` | Sequence | The pipeline's permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). |
| `photon` | Boolean | Whether Photon is enabled for this pipeline. This key is ignored if `serverless` is set to `true`. |
| `restart_window` | Map | Defines a restart window for this pipeline. Pipelines can be restarted within this window without falling behind. |
| `root_path` | String | The root path for this pipeline. This is used as the root directory when editing the pipeline in the Databricks user interface and it is added to sys.path when executing Python sources during pipeline execution. *Added in Databricks CLI version 0.253.0* |
| `run_as` | Map | The identity that the pipeline runs as. If not specified, the pipeline runs as the user who created the pipeline. Specify exactly one of `user_name`, `service_principal_name`, or `group_name`. If more than one is specified, an error is thrown. See [Set the run-as identity to a group](<../../07_Data_Engineering/configure_pipeline/_index.md>). *Added in Databricks CLI version 0.241.0* |
| `schema` | String | The default schema (database) where tables are read from or published to. *Added in Databricks CLI version 0.230.0* |
| `serverless` | Boolean | Whether serverless compute is enabled for this pipeline. |
| `storage` | String | The DBFS root directory for storing checkpoints and tables. |
| `tags` | Map | A map of tags associated with the pipeline. These are forwarded to the cluster as cluster tags, and are therefore subject to the same limitations. A maximum of 25 tags can be added to the pipeline. *Added in Databricks CLI version 0.256.0* |
| `target` | String | Target schema (database) to add tables in this pipeline to. Exactly one of `schema` or `target` must be specified. To publish to Unity Catalog, also specify `catalog`. This legacy field is deprecated for pipeline creation in favor of the `schema` field. |
| `usage_policy_id` | String | The ID of the serverless usage policy to use for this pipeline. *Added in Databricks CLI version 0.273.0* |
