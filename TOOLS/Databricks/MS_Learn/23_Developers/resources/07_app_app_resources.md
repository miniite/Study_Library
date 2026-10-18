---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/07_app_app_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - app - app.resources

[← app - app.git\_source](<06_app_app_git_source.md>) · [app - app.telemetry\_export\_destinations →](<08_app_app_telemetry_export_destinati.md>) · section 7/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

A list of compute resources for the app.

Each item in the list is an `AppResource`:

| Key | Type | Description |
| --- | --- | --- |
| `app` | Map | App name and permissions |
| `description` | String | The description of the app resource. |
| `database` | Map | The settings that identify the Lakebase Provisioning database to use. See [app.resources.database](#app-resources-database). |
| `experiment` | Map | The settings that identify the MLflow experiment to use. See [app.resources.experiment](#app-resources-experiment). |
| `genie_space` | Map | The settings that identify the Genie Agent to use. See [app.resources.genie\_space](#app-resources-genie_space). |
| `job` | Map | The settings that identify the job resource to use. See [app.resources.job](#app-resources-job). |
| `name` | String | The name of the app resource. |
| `postgres` | Map | The settings that identify the Lakebase Autoscaling database to use. See [app.resources.postgres](#app-resources-postgres). |
| `secret` | Map | The settings that identify the Azure Databricks secret resource to use. See [app.resources.secret](#app-resources-secret). |
| `serving_endpoint` | Map | The settings that identify the model serving endpoint resource to use. See [app.resources.serving\_endpoint](#app-resources-serving_endpoint). |
| `sql_warehouse` | Map | The settings that identify the SQL warehouse resource to use. See [app.resources.sql\_warehouse](#app-resources-sql_warehouse). |
| `uc_securable` | Map | The settings that identify the Unity Catalog securable to use. See [app.resources.uc\_securable](#app-resources-uc_securable). |

#### app.resources.database

**`Type: Map`**

The settings that identify the Lakebase database to use.

| Key | Type | Description |
| --- | --- | --- |
| `database_name` | String | The name of the database. |
| `instance_name` | String | The name of the database instance. |
| `permission` | String | The permission level for the database. Valid values are `CAN_CONNECT_AND_CREATE`. |

#### app.resources.experiment

**`Type: Map`**

The settings that identify the MLflow experiment to use.

| Key | Type | Description |
| --- | --- | --- |
| `experiment_id` | String | The ID of the MLflow experiment. |
| `permission` | String | The permission level for the experiment. Valid values include `CAN_READ`, `CAN_EDIT`, `CAN_MANAGE`. |

#### app.resources.genie\_space

**`Type: Map`**

The settings that identify the Genie Agent to use.

| Key | Type | Description |
| --- | --- | --- |
| `name` | String | The name of the Genie Agent. |
| `permission` | String | The permission level for the space. Valid values include `CAN_VIEW`, `CAN_EDIT`, `CAN_MANAGE`, `CAN_RUN`. |
| `space_id` | String | The ID of the Genie Agent, for example `550e8400-e29b-41d4-a716-999955440000`. |

#### app.resources.job

**`Type: Map`**

The settings that identify the job resource to use.

| Key | Type | Description |
| --- | --- | --- |
| `id` | String | The ID of the job. |
| `permission` | String | The permission level for the job. Valid values include `CAN_VIEW`, `CAN_MANAGE_RUN`, `CAN_MANAGE`, `IS_OWNER`. |

#### app.resources.postgres

**`Type: Map`**

The settings that identify the Lakebase Autoscaling database to use.

| Key | Type | Description |
| --- | --- | --- |
| `branch` | String | The name of the branch, for example, `projects/proj-abc123/branches/branch-xyz789`. |
| `database` | String | The name of the database instance, for example, `projects/proj-abc123/branches/branch-xyz789/databases/db-456`. |
| `permission` | String | The permission level for the database. Valid values are `CAN_CONNECT_AND_CREATE`. |

#### app.resources.secret

**`Type: Map`**

The settings that identify the Azure Databricks secret resource to use.

| Key | Type | Description |
| --- | --- | --- |
| `key` | String | The key of the secret to grant permission. |
| `permission` | String | The permission level for the secret. Valid values include `READ`, `WRITE`, `MANAGE`. |
| `scope` | String | The name of the secret scope. |

#### app.resources.serving\_endpoint

**`Type: Map`**

The settings that identify the model serving endpoint resource to use.

| Key | Type | Description |
| --- | --- | --- |
| `name` | String | The name of the serving endpoint. |
| `permission` | String | The permission level for the serving endpoint. Valid values include `CAN_QUERY`, `CAN_MANAGE`, `CAN_VIEW`. |

#### app.resources.sql\_warehouse

**`Type: Map`**

The settings that identify the SQL warehouse to use.

| Key | Type | Description |
| --- | --- | --- |
| `id` | String | The ID of the SQL warehouse. |
| `permission` | String | The permission level for the SQL warehouse. Valid values include `CAN_USE`, `CAN_MANAGE`, `IS_OWNER`. |

#### app.resources.uc\_securable

**`Type: Map`**

The settings that identify the Unity Catalog securable to use. Apps support volumes, tables, functions, connections, and model services as securable resources.

| Key | Type | Description |
| --- | --- | --- |
| `permission` | String | The permission level for the Unity Catalog securable. Valid values depend on the `securable_type`:   - `VOLUME`: `READ_VOLUME`, `WRITE_VOLUME` - `TABLE`: `SELECT`, `MODIFY` - `FUNCTION`: `EXECUTE` - `CONNECTION`: `USE_CONNECTION` - `MODEL_SERVICE`: `EXECUTE` |
| `securable_full_name` | String | The full name of the Unity Catalog securable, in the format `catalog.schema.name`. For a connection, use the connection name. |
| `securable_type` | String | The type of the Unity Catalog securable. Valid values are `VOLUME`, `TABLE`, `FUNCTION`, `CONNECTION`, and `MODEL_SERVICE`. |

Note

For volumes, tables, and functions, the app's service principal also needs `USE CATALOG` and `USE SCHEMA` privileges on the parent catalog and schema. Azure Databricks grants these privileges automatically when you add the securable as an app resource.
