---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/properties/02_Pipeline_configurations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline properties reference - Pipeline configurations

[← Lakeflow pipelines configuration and Apache Spark™ Declarative Pipelines + How to set properties](<01_Lakeflow_pipelines_configuration_a.md>) · [Pipeline table properties →](<03_Pipeline_table_properties.md>) · section 2/5 of [Pipeline properties reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Reference for Lakeflow pipelines configuration settings, table properties, trigger intervals, and cluster attributes that are not user-settable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/properties](https://learn.microsoft.com/en-us/azure/databricks/ldp/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **`id`**

  Type: `string`

  A globally unique identifier for this pipeline. The identifier is assigned by the system and cannot be changed.

  *Lakeflow pipelines only. SDP does not assign a pipeline identifier*
- **`name`**

  Type: `string`

  A user-friendly name for this pipeline. The name can be used to identify pipeline jobs in the UI.

  *Available in SDP as the required `name` field*
- **`configuration`**

  Type: `object`

  An optional list of settings to add to the Spark configuration of the cluster that runs the pipeline. These settings are read by the pipeline runtime and available to pipeline queries through the Spark configuration.

  Elements must be formatted as `key:value` pairs.

  *Available in SDP as `configuration`*
- **`parameters`**

  Type: `object`

  Important

  This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

  An optional map of key-value pairs that pipeline source code can reference using [named parameter](<../../09_Data_warehousing/query_parameters.md>) syntax (for example, `:source_catalog`). Use parameters to reuse the same pipeline source code across environments or datasets without editing the source.

  Keys can contain alphanumeric characters, underscores (`_`), hyphens (`-`), and periods (`.`). Values are always strings.

  You can override these defaults when starting an update, on a pipeline task in a job, or with pushed-down job parameters. Pipeline parameters can only be referenced from SQL source code. See [Use parameters with pipelines](<../parameters/_index.md>).

  *Lakeflow pipelines only*
- **`libraries`**

  Type: `array of objects`

  An array of code files containing the pipeline code and required artifacts.

  *Available in SDP as `libraries`, specified as a list of source-file glob patterns rather than an array of code file objects*
- **`clusters`**

  Type: `array of objects`

  An array of specifications for the clusters to run the pipeline.

  If this is not specified, pipelines automatically select a default cluster configuration for the pipeline.

  *Lakeflow pipelines only. SDP does not manage compute*
- **`development`**

  Type: `boolean`

  A flag indicating whether to run the pipeline in
  `development` or `production` mode.

  The default value is `false`.

  *Lakeflow pipelines only*
- **`notifications`**

  Type: `array of objects`

  An optional array of specifications for email notifications when a pipeline update completes, fails with a retryable error, fails with a non-retryable error, or a flow fails.

  *Lakeflow pipelines only*
- **`continuous`**

  Type: `boolean`

  A flag indicating whether to run the pipeline continuously.

  The default value is `false`.

  *Lakeflow pipelines only*
- **`catalog`**

  Type: `string`

  The name of the default catalog for the pipeline, where all datasets and metadata for pipeline are published. Setting this value enables Unity Catalog for the pipeline.

  If left unset, the pipeline publishes to the legacy Hive metastore using the location specified in `storage`.

  In legacy publishing mode, specifies the catalog containing the target schema where all datasets from the current pipeline are published. See [LIVE schema (legacy)](<../live_schema.md>).

  *Available in SDP as `catalog`*
- **`schema`**

  Type: `string`

  The name of the default schema for the pipeline, where all datasets and metadata for the pipeline are published by default. See [Set the target catalog and schema](<../target_schema.md>).

  *Available in SDP as `database`, which also accepts the alias `schema`*
- **`target` (legacy)**

  Type: `string`

  The name of the default schema for the pipeline, where all datasets and metadata for the pipeline are published by default. Using `schema` instead of `target` is preferred.

  *Lakeflow pipelines only*
- **`storage` (legacy)**

  Type: `string`

  A location on DBFS or cloud storage where output data and metadata required for pipeline execution are stored. Tables and metadata are stored in subdirectories of this location.

  When the `storage` setting is not specified, the system defaults to a location in `dbfs:/pipelines/`.

  The `storage` setting cannot be changed after a pipeline is created.

  *Available in SDP as the required `storage` field. In Lakeflow pipelines, `storage` is a legacy setting*
- **`channel`**

  Type: `string`

  The version of the pipeline runtime to use. The supported values are:

  - `preview` to test your pipeline with upcoming changes to the runtime version.
  - `current` to use the current runtime version.

  The `channel` field is optional. The default value is
  `current`. Databricks recommends using the current runtime version for production workloads.

  *Lakeflow pipelines only*
- **`edition`**

  Type `string`

  The product edition to run the pipeline. This setting allows you to choose the best product edition based on the requirements of your pipeline:

  - `CORE` to run streaming ingest workloads.
  - `PRO` to run streaming ingest and change data capture (CDC) workloads.
  - `ADVANCED` to run streaming ingest workloads, CDC workloads, and workloads that require expectations to enforce data quality constraints.

  The `edition` field is optional. The default value is
  `ADVANCED`.

  *Lakeflow pipelines only*
- **`photon`**

  Type: `boolean`

  A flag indicating whether to use [What is Photon?](<../../18_Compute/photon.md>) to run the pipeline. Photon is the Azure Databricks high performance Spark engine. Photon-enabled pipelines are billed at a different rate than non-Photon pipelines.

  The `photon` field is optional. The default value is `false`.

  *Lakeflow pipelines only*
- **`serverless`**

  Type: `boolean`

  A flag indicating whether the pipeline uses serverless compute. See [Configure a serverless pipeline](<../serverless.md>).

  *Lakeflow pipelines only*
- **`event_log`**

  Type: `object`

  Configuration for the pipeline's event log destination, as an object with `name`, `catalog`, and `schema` fields that publish the event log to a Unity Catalog table. See [Pipeline event log](<../monitor_event_logs/_index.md>).

  *Lakeflow pipelines only*
- **`tags`**

  Type: `object`

  An optional map of user-defined tags for the pipeline. A maximum of 25 tags can be added.

  *Lakeflow pipelines only*
- **`budget_policy_id`**

  Type: `string`

  The ID of the serverless budget policy to apply to this pipeline, used to attribute serverless usage for cost tracking. This field appears in the JSON or YAML configuration only when you explicitly set a policy. If it is unset, Azure Databricks resolves a default policy automatically. The resolved policy is shown in the pipeline settings UI, but it is not written to the JSON or YAML configuration.

  *Lakeflow pipelines only*
- **`root_path`**

  Type: `string`

  The root path for the pipeline. When set, this directory is added to `sys.path` when executing Python source files, so modules can be imported relative to it.

  *Lakeflow pipelines only*
- **`environment`**

  Type: `object`

  An environment specification used to install Python dependencies for the pipeline.

  *Lakeflow pipelines only*
- **`pipelines.maxFlowRetryAttempts`**

  Type: `int`

  If a retryable failure occurs during a pipeline update, this is the maximum number of times to retry a flow before failing the pipeline update.

  Use this to bound retries on a single flow that's prone to retryable failures so it can't stall an entire update.

  Default: Two retry attempts. When a retryable failure occurs, the pipeline runtime attempts to run the flow three times, including the original attempt.

  *Lakeflow pipelines only*
- **`pipelines.numUpdateRetryAttempts`**

  Type: `int`

  If a retryable failure occurs during an update, this is the maximum number of times to retry the update before permanently failing the update. The retry is run as a full update.

  Use this to bound retries on an entire update, so a stuck update fails permanently rather than retrying indefinitely.

  This parameter applies only to pipelines using [automatic retry and restart behavior](<../updates/_index.md>). Retries are not attempted for ad-hoc updates run from the editor or when you run a `Validate` update.

  Default:

  - Five for triggered pipelines.
  - Unlimited for continuous pipelines.

  *Lakeflow pipelines only*
