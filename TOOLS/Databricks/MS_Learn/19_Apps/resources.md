---
id: "TOOLS/Databricks/MS_Learn/19_Apps/resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add resources to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/resources)

<!-- explainer:start -->
> **From Microsoft Learn** - This article covers adding resources and managing secrets for your Databricks app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your Databricks apps can integrate with various Azure Databricks platform features, such as Databricks SQL for querying data, Lakeflow Jobs for data ingestion and processing, Model Serving to access AI models, and Azure Databricks secrets for managing sensitive information. In the context of apps, these platform features are referred to as *resources*.

## Why use resources?

To keep apps portable and secure, avoid hardcoding resource IDs. For example, instead of embedding a fixed SQL warehouse ID in your app code, configure the SQL warehouse as a resource through the Databricks Apps UI.

Using Databricks Apps resources instead of direct API calls has several benefits:

- Automatically manages credentials and permissions, which eliminates manual token handling in your code.
- Handles resource paths, endpoints, and connection details automatically.
- Provides secure, managed access instead of requiring self-managed credentials for direct API calls.
- Keeps apps portable between environments without code changes.

## Supported resource types

The following table lists all resource types that you can add to your Databricks app:

| Resource type | Description | Default resource key | Available permissions |
| --- | --- | --- | --- |
| [Databricks app](<apps_resource.md>) | App-to-app communication and invocation | `app` | - Can use |
| [Genie Agent](<genie.md>) | AI-powered analytics interface for natural language queries | `genie-space` | - Can view - Can run - Can edit - Can manage |
| [Lakebase database](<lakebase.md>) | PostgreSQL database for data storage and querying | `postgres` (Lakebase Autoscaling), `database` (Lakebase Provisioned) | - Can connect and create |
| [Lakeflow job](<lakeflow.md>) | Data ingestion and processing workflows | `job` | - Can view - Can manage run - Can manage |
| [MLflow experiments](<mlflow.md>) | AI application observability, evaluation, and experiment tracking | `experiment` | - Can read - Can edit - Can manage |
| [Model serving endpoint (Model)](<model_serving.md>) | Machine learning model deployment for inference requests | `model` | - Can view - Can query - Can manage |
| [Unity Gateway model service (Model)](<unity_gateway.md>) | Governed AI model inference through Unity Gateway with Unity Catalog access control | `model` | - Can execute |
| [Secret](<secrets.md>) | Secure storage for sensitive values like API keys and tokens | `secret` | - Can read - Can write - Can manage |
| [SQL warehouse](<sql_warehouse.md>) | Compute resources for running SQL queries | `sql-warehouse` | - Can use - Can manage |
| [Unity Catalog connection](<connections.md>) | Managed connections to external data sources | `connection` | - Use Connection |
| [Unity Catalog table](<tables.md>) | Structured data storage with fine-grained access control | `table` | - Select - Modify |
| [User-defined function](<functions.md>) | Registered SQL and Python functions in Unity Catalog | `function` | - Can execute |
| [Unity Catalog volume](<uc_volumes.md>) | File storage in Unity Catalog for app artifacts and data | `volume` | - Can read - Can read and write |
| [AI Search index](<vector_search.md>) | Semantic search and similarity-based retrieval from vector embeddings | `vector-search-index` | - Can select |

## Prerequisites

To add a resource to an app, the following conditions must be met:

- The resource must exist.
- The user adding the resource must have the `Can manage` permission on the resource and the app.

Apps run with least privilege and rely on existing resources within the Azure Databricks platform. When deployed, the app’s service principal accesses these resources and must have the necessary permissions, such as table-level access for SQL queries or read access to secrets. See [Configure authorization in a Databricks app](<auth/_index.md>).

## Configure resources for your app

Resources allow your app to securely connect to services that it depends on, without hardcoding sensitive or environment-specific values.

Add resources directly in the Databricks Apps UI when you create or edit an app.

1. In the **App resources** section when you create or edit an app, click **+ Add resource**.
2. Select the resource type you want to add.
3. Set the permissions for the app service principal on the resource.
4. Assign a key to the resource, and reference that key in your `app.yaml` file.

![Adding a SQL warehouse as an app resource in the UI](<../_media/add_resource_warehouse_a2e1c8_72f2b1.png>)

Note

If you define your app using Declarative Automation Bundles, you specify resources in YAML as part of your bundle configuration instead of using the UI. See [app.resources](<../23_Developers/resources/_index.md>).

## Manage app access to resources

Each app has a dedicated [service principal](<auth/01_App_authorization.md#app-authorization>). Follow these best practices to manage access securely.

- Use the app's service principal for authentication. Never hardcode personal access tokens (PATs) in your code. Access credentials are automatically injected as environment variables:
  - `DATABRICKS_CLIENT_ID`
  - `DATABRICKS_CLIENT_SECRET`
- Don't share service principal credentials between apps or across users. Each app should use its own dedicated credentials for isolation and security.
- Apply least privilege access. Grant only the minimum required permissions to the app's service principal. For example:
  - Grant `CAN USE` on a SQL warehouse if the app only needs to run queries.
  - Grant `CAN QUERY` on a serving endpoint if the app only sends inference requests.
  - Grant `SELECT` or `MODIFY` on Unity Catalog tables based on the app’s data access needs.

## Next steps

After you add resources to your app, reference these resources in the `env` section of your app configuration using the `valueFrom` field. For instructions, see [Define environment variables in a Databricks app](<environment_variables.md>). For a reference that shows the value that `valueFrom` resolves to for each resource type, see [`valueFrom` reference](<environment_variables.md#valuefrom-reference>).
