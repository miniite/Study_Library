---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/08_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - resources

[← python](<07_python.md>) · [run\_as →](<09_run_as.md>) · section 8/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Defines the resources for the bundle, where each key is the name of the resource, and the value is a Map that defines the resource. For more information about Declarative Automation Bundles supported resources, and resource definition reference, see [Declarative Automation Bundles resources](<../resources/_index.md>).

The `resources` mapping can appear as a top-level mapping, or it can be a child of one or more of the targets in the top-level [targets](#targets) mapping, and includes zero or one of the [supported resource types](<../resources/_index.md>). Each resource type mapping includes one or more individual resource declarations, which must each have a unique name. These individual resource declarations use the corresponding object's create operation's request payload, expressed in YAML, to define the resource. Supported properties for a resource are the corresponding object's supported fields.

Create operation request payloads are documented in the [Databricks REST API Reference](https://docs.databricks.com/api/workspace/introduction), and the `databricks bundle schema` command outputs all supported object schemas. In addition, the `databricks bundle validate` command returns warnings if unknown resource properties are found in bundle configuration files.

For more information about resources supported in bundles, as well as common configuration and examples, see [Declarative Automation Bundles resources](<../resources/_index.md>) and [Bundle configuration examples](<../examples_aa3d9c/_index.md>).

```yaml
resources:
  <resource-type>:
    <resource-name>:
      <resource-field-name>: <resource-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `alerts` | Map | The alert (v2) definitions for the bundle, where each key is the name of the alert. See [alert](<../resources/_index.md>). *Added in Databricks CLI version 0.279.0* |
| `apps` | Map | The Databricks app definitions for the bundle, where each key is the name of the app. See [app](<../resources/_index.md>). *Added in Databricks CLI version 0.239.0* |
| `catalogs` | Map | The catalog (Unity Catalog) definitions for the bundle, where each key is the name of a catalog. See [catalogs](<../resources/09_catalogs.md#catalogs>). *Added in Databricks CLI version 0.287.0* |
| `clusters` | Map | The cluster definitions for the bundle, where each key is the name of a cluster. See [cluster](<../resources/_index.md>). |
| `dashboards` | Map | The dashboard definitions for the bundle, where each key is the name of the dashboard. See [dashboard](<../resources/_index.md>). *Added in Databricks CLI version 0.232.0* |
| `database_catalogs` | Map | The database catalog definitions for the bundle, where each key is the name of the database catalog. See [database\_catalog](<../resources/_index.md>). *Added in Databricks CLI version 0.265.0* |
| `database_instances` | Map | The database instance definitions for the bundle, where each key is the name of the database instance. See [database\_instance](<../resources/_index.md>). *Added in Databricks CLI version 0.265.0* |
| `experiments` | Map | The experiment definitions for the bundle, where each key is the name of the experiment. See [experiment](<../resources/_index.md>). |
| `external_locations` | Map | The external location definitions for the bundle, where each key is the name of the location. See [external\_location (Unity Catalog)](<../resources/_index.md>). *Added in Databricks CLI version 0.289.0* |
| `genie_spaces` | Map | The Genie agent definitions for the bundle, where each key is the name of the Genie agent. See [genie\_space](<../resources/_index.md>). *Added in Databricks CLI version 1.3.0* |
| `instance_pools` | Map | The instance pool definitions for the bundle, where each key is the name of the instance pool. See [instance\_pool](<../resources/_index.md>). *Added in Databricks CLI version 1.9.0* |
| `job_runs` | Map | The job run definitions for the bundle, where each key is the name of the job run. Each job run triggers a run of an existing job as part of bundle deployment. See [job\_run](<../resources/_index.md>). *Added in Databricks CLI version 1.7.0* |
| `jobs` | Map | The job definitions for the bundle, where each key is the name of the job. See [job](<../resources/_index.md>). |
| `mcp_services` | Map | The MCP service definitions for the bundle, where each key is the name of the MCP service. See [mcp\_service](<../resources/_index.md>). *Added in Databricks CLI version 1.17.0* |
| `model_provider_services` | Map | The model provider service definitions for the bundle, where each key is the name of the model provider service. See [model\_provider\_service](<../resources/_index.md>). *Added in Databricks CLI version 1.17.0* |
| `model_services` | Map | The model service definitions for the bundle, where each key is the name of the model service. See [model\_service](<../resources/_index.md>). *Added in Databricks CLI version 1.17.0* |
| `model_serving_endpoints` | Map | The model serving endpoint definitions for the bundle, where each key is the name of the model serving endpoint. See [model\_serving\_endpoint](<../resources/_index.md>). |
| `models` | Map | The model definitions for the bundle, where each key is the name of the model. See [model (legacy)](<../resources/_index.md>). |
| `pipelines` | Map | The pipeline definitions for the bundle, where each key is the name of the pipeline. See [pipeline](<../resources/_index.md>). |
| `postgres_branches` | Map | The Postgres branch definitions for the bundle, where each key is the name of the Lakebase branch. See [postgres\_branch](<../resources/_index.md>). *Added in Databricks CLI version 0.287.0* |
| `postgres_catalogs` | Map | The Postgres catalog definitions for the bundle, where each key is the name of the catalog. See [postgres\_catalog](<../resources/_index.md>). *Added in Databricks CLI version 1.0.0* |
| `postgres_databases` | Map | The Postgres database definitions for the bundle, where each key is the name of the database. See [postgres\_database](<../resources/_index.md>). *Added in Databricks CLI version 1.4.0* |
| `postgres_endpoints` | Map | The Postgres endpoint definitions for the bundle, where each key is the name of the Lakebase compute endpoint. See [postgres\_endpoint](<../resources/_index.md>). *Added in Databricks CLI version 0.287.0* |
| `postgres_projects` | Map | The Postgres project definitions for the bundle, where each key is the name of the Lakebase project. See [postgres\_project](<../resources/_index.md>). *Added in Databricks CLI version 0.287.0* |
| `postgres_roles` | Map | The Postgres role definitions for the bundle, where each key is the name of the role. See [postgres\_role](<../resources/_index.md>). *Added in Databricks CLI version 1.4.0* |
| `postgres_snapshot_schedules` | Map | The Postgres snapshot schedule definitions for the bundle, where each key is the name of the snapshot schedule. Each entry configures the automatic-snapshot cadences for a branch of a Lakebase Autoscaling project. See [postgres\_snapshot\_schedule](<../resources/_index.md>). *Added in Databricks CLI version 1.16.0* |
| `postgres_synced_tables` | Map | The Postgres synced table definitions for the bundle, where each key is the name of the synced table. See [postgres\_synced\_table](<../resources/_index.md>). *Added in Databricks CLI version 1.0.0* |
| `quality_monitors` | Map | The quality monitor definitions for the bundle, where each key is the name of the quality monitor. See [quality\_monitor (Unity Catalog)](<../resources/_index.md>). |
| `registered_models` | Map | The registered model definitions for the bundle, where each key is the name of the Unity Catalog registered model. See [registered\_model (Unity Catalog)](<../resources/_index.md>). |
| `schemas` | Map | The schema definitions for the bundle, where each key is the name of the schema. See [schema (Unity Catalog)](<../resources/_index.md>). |
| `secret_scopes` | Map | The secret scope definitions for the bundle, where each key is the name of the secret scope. See [secret\_scope](<../resources/_index.md>). *Added in Databricks CLI version 0.252.0* |
| `sql_warehouses` | Map | The SQL warehouse definitions for the bundle, where each key is the name of the SQL warehouse. See [sql\_warehouse](<../resources/_index.md>). *Added in Databricks CLI version 0.260.0* |
| `synced_database_tables` | Map | The synced database table definitions for the bundle, where each key is the name of the database table. See [synced\_database\_table](<../resources/_index.md>). *Added in Databricks CLI version 0.266.0* |
| `vector_search_endpoints` | Map | The AI Search endpoint definitions for the bundle, where each key is the name of the AI Search endpoint. See [vector\_search\_endpoint](<../resources/_index.md>). *Added in Databricks CLI version 0.298.0* |
| `vector_search_indexes` | Map | The vector search index definitions for the bundle, where each key is the name of the vector search index. See [vector\_search\_index](<../resources/_index.md>). *Added in Databricks CLI version 1.1.0* |
| `volumes` | Map | The volume definitions for the bundle, where each key is the name of the volume. See [volume (Unity Catalog)](<../resources/_index.md>). *Added in Databricks CLI version 0.236.0* |

#### Example

The following example configuration defines a job resource:

```yaml
resources:
  jobs:
    hello-job:
      name: hello-job
      tasks:
        - task_key: hello-task
          existing_cluster_id: 1234-567890-abcde123
          notebook_task:
            notebook_path: ./hello.py
```
