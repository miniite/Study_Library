---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/01_Supported_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - Supported resources

[← overview](<_index.md>) · [alert →](<02_alert.md>) · section 1/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists supported resource types for bundles (YAML and Python, where applicable). Some resources can be created by defining them in a bundle and deploying the bundle, and some resources can only be created by referencing an existing asset to include in the bundle.

Resource configuration defines a Databricks object that corresponds to a [Databricks REST API](https://docs.databricks.com/api/workspace/introduction) object. The REST API object's supported create request fields, expressed as YAML, are the resource's supported keys. Links to documentation for each resource's corresponding object are in the table below.

Tip

The `databricks bundle validate` command returns warnings if unknown resource properties are found in bundle configuration files.

| Resource | [Python support](<../python_f37fab/_index.md>) | Corresponding REST API object |
| --- | --- | --- |
| [alert](#alerts) | [Alerts](https://databricks.github.io/cli/python/databricks.bundles.alerts.html) | [Alert object](https://docs.databricks.com/api/workspace/alertsv2/createalert) |
| [app](#apps) | [Apps](https://databricks.github.io/cli/python/databricks.bundles.apps.html) | [App object](https://docs.databricks.com/api/workspace/apps/create) |
| [catalog](#catalogs) (Unity Catalog) | [Catalogs](https://databricks.github.io/cli/python/databricks.bundles.catalogs.html) | [Catalog object](https://docs.databricks.com/api/workspace/catalogs/create) |
| [cluster](#clusters) | [Clusters](https://databricks.github.io/cli/python/databricks.bundles.clusters.html) | [Cluster object](https://docs.databricks.com/api/workspace/clusters/create) |
| [cluster\_policy](#cluster_policies) | [Cluster policies](https://databricks.github.io/cli/python/databricks.bundles.cluster_policies.html) | [Cluster policy object](https://docs.databricks.com/api/workspace/clusterpolicies/create) |
| [dashboard](#dashboards) | [Dashboards](https://databricks.github.io/cli/python/databricks.bundles.dashboards.html) | [Dashboard object](https://docs.databricks.com/api/workspace/lakeview/create) |
| [database\_catalog](#database_catalogs) | [Database catalogs](https://databricks.github.io/cli/python/databricks.bundles.database_catalogs.html) | [Database catalog object](https://docs.databricks.com/api/workspace/database/createdatabasecatalog) |
| [database\_instance](#database_instances) | [Database instances](https://databricks.github.io/cli/python/databricks.bundles.database_instances.html) | [Database instance object](https://docs.databricks.com/api/workspace/database/createdatabaseinstance) |
| [experiment](#experiments) | [Experiments](https://databricks.github.io/cli/python/databricks.bundles.experiments.html) | [Experiment object](https://docs.databricks.com/api/workspace/experiments/createexperiment) |
| [external\_location](#external_locations) (Unity Catalog) | [External locations](https://databricks.github.io/cli/python/databricks.bundles.external_locations.html) | [External location object](https://docs.databricks.com/api/workspace/externallocations/create) |
| [genie\_spaces](#genie_spaces) | [Genie spaces](https://databricks.github.io/cli/python/databricks.bundles.genie_spaces.html) | [Genie agents](https://docs.databricks.com/api/workspace/genie/createspace) |
| [instance\_pool](#instance_pools) | [Instance pools](https://databricks.github.io/cli/python/databricks.bundles.instance_pools.html) | [Instance pool object](https://docs.databricks.com/api/workspace/instancepools/create) |
| [job](#jobs) | [Jobs](https://databricks.github.io/cli/python/databricks.bundles.jobs.html) | [Job object](https://docs.databricks.com/api/workspace/jobs/create) |
| [job\_run](#job_runs) | [Job runs](https://databricks.github.io/cli/python/databricks.bundles.job_runs.html) | [Job run object](https://docs.databricks.com/api/workspace/jobs/runnow) |
| [mcp\_service](#mcp_services) | [MCP services](https://databricks.github.io/cli/python/databricks.bundles.mcp_services.html) | [MCP service object](https://docs.databricks.com/api/ai-gateway/v1/mcp-service) |
| [model (legacy)](#models) | [Models](https://databricks.github.io/cli/python/databricks.bundles.models.html) | [Model (legacy) object](https://docs.databricks.com/api/workspace/modelregistry/createmodel) |
| [model\_provider\_service](#model_provider_services) | [Model provider services](https://databricks.github.io/cli/python/databricks.bundles.model_provider_services.html) | [Model provider service object](https://docs.databricks.com/api/ai-gateway/v1/model-provider-service) |
| [model\_service](#model_services) | [Model services](https://databricks.github.io/cli/python/databricks.bundles.model_services.html) | [Model service object](https://docs.databricks.com/api/ai-gateway/v1/model-service) |
| [model\_serving\_endpoint](#model_serving_endpoints) | [Model serving endpoints](https://databricks.github.io/cli/python/databricks.bundles.model_serving_endpoints.html) | [Model serving endpoint object](https://docs.databricks.com/api/workspace/servingendpoints/create) |
| [pipeline](#pipelines) | [Pipelines](https://databricks.github.io/cli/python/databricks.bundles.pipelines.html) | [Pipeline object](https://docs.databricks.com/api/workspace/pipelines/create) |
| [postgres\_branch](#postgres_branches) |  | [Postgres branch object](https://docs.databricks.com/api/workspace/postgres/createbranch) |
| [postgres\_catalog](#postgres_catalogs) |  | [Postgres catalog object](https://docs.databricks.com/api/workspace/postgres/createcatalog) |
| [postgres\_database](#postgres_databases) |  | [Postgres database object](https://docs.databricks.com/api/workspace/postgres/createdatabase) |
| [postgres\_endpoint](#postgres_endpoints) |  | [Postgres compute endpoint object](https://docs.databricks.com/api/workspace/postgres/createendpoint) |
| [postgres\_project](#postgres_projects) |  | [Postgres project object](https://docs.databricks.com/api/workspace/postgres/createproject) |
| [postgres\_role](#postgres_roles) |  | [Postgres role object](https://docs.databricks.com/api/workspace/postgres/createrole) |
| [postgres\_snapshot\_schedule](#postgres_snapshot_schedules) |  | [Postgres snapshot schedule object](https://docs.databricks.com/api/postgres/v1/update-snapshot-schedule) |
| [postgres\_synced\_table](#postgres_synced_tables) |  | [Postgres synced table object](https://docs.databricks.com/api/workspace/postgres/createsyncedtable) |
| [quality\_monitor](#quality_monitors) | [Quality monitors](https://databricks.github.io/cli/python/databricks.bundles.quality_monitors.html) | [Quality monitor object](https://docs.databricks.com/api/workspace/qualitymonitors/create) |
| [registered\_model](#registered_models) (Unity Catalog) | [Registered models](https://databricks.github.io/cli/python/databricks.bundles.registered_models.html) | [Registered model object](https://docs.databricks.com/api/workspace/registeredmodels/create) |
| [schema](#schemas) (Unity Catalog) | [Schemas](https://databricks.github.io/cli/python/databricks.bundles.schemas.html) | [Schema object](https://docs.databricks.com/api/workspace/schemas/create) |
| [secret](#secrets) (Unity Catalog) | [Secrets](https://databricks.github.io/cli/python/databricks.bundles.secrets.html) | [Secret object](https://docs.databricks.com/api/workspace/secretsuc/createsecret) |
| [secret\_scope](#secret_scopes) | [Secret scopes](https://databricks.github.io/cli/python/databricks.bundles.secret_scopes.html) | [Secret scope object](https://docs.databricks.com/api/workspace/secrets/createscope) |
| [sql\_warehouse](#sql_warehouses) | [SQL warehouses](https://databricks.github.io/cli/python/databricks.bundles.sql_warehouses.html) | [SQL warehouse object](https://docs.databricks.com/api/workspace/warehouses/create) |
| [synced\_database\_table](#database_tables) | [Synced database tables](https://databricks.github.io/cli/python/databricks.bundles.synced_database_tables.html) | [Synced database table object](https://docs.databricks.com/api/workspace/database/createsynceddatabasetable) |
| [vector\_search\_endpoint](#vector_search_endpoints) | [Vector search endpoints](https://databricks.github.io/cli/python/databricks.bundles.vector_search_endpoints.html) | [AI Search endpoint object](https://docs.databricks.com/api/workspace/vectorsearchendpoints/createendpoint) |
| [vector\_search\_index](#vector_search_indexes) | [Vector search indexes](https://databricks.github.io/cli/python/databricks.bundles.vector_search_indexes.html) | [Vector search index object](https://docs.databricks.com/api/workspace/vectorsearchindexes/createindex) |
| [volume](#volumes) (Unity Catalog) | [Volumes](https://databricks.github.io/cli/python/databricks.bundles.volumes.html) | [Volume object](https://docs.databricks.com/api/workspace/volumes/create) |
