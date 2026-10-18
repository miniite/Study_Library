---
id: "TOOLS/Databricks/MS_Learn/19_Apps/environment_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/environment-variables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Define environment variables in a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/environment-variables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to define environment variables for an app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/environment-variables](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/environment-variables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks automatically sets certain environment variables in the app runtime environment. These variables provide essential information about the app and workspace, and are accessible to all Databricks apps by default. For a list of default variables, see [Databricks Apps environment](<system_env.md>).

If your app requires additional environment variables, define them in the [app.yaml](<app_runtime.md>) configuration file in the `env` section. Each variable requires a name and a value. Variables can use a hardcoded value or reference an external source.

For example:

```yaml
env:
  - name: LOG_LEVEL
    value: 'debug'
```

Only hardcode values when they're static, non-sensitive, and consistent across environments. Examples include `value: "true"` for feature toggles, `value: "us-west"` for fixed regions, or `value: "UTC"` for default timezones.

Important

To keep your app secure and portable, never reference secret keys or other sensitive values directly in your app configuration. For example, avoid embedding secret values in the `value` field of an environment variable or directly in your source code. Instead, use the `valueFrom` field to securely reference secrets and other managed resources defined in your resources block. This ensures secrets are retrieved from Azure Databricks at runtime and are never exposed in plaintext in your configuration files.

## Use environment variables to access resources

If you [define app resources](<resources.md>), such as SQL warehouses or secrets, reference these resources in the `env` section of your `app.yaml` file using the `valueFrom` field. This connects environment variables in your app to the resource keys defined in `resources`.

Example `app.yaml` snippet:

```yaml
env:
  - name: WAREHOUSE_ID
    valueFrom: sql_warehouse

  - name: SECRET_KEY
    valueFrom: secret
```

Then, in your app code, access them as environment variables:

### Python

```python
import os

warehouse_id = os.getenv("WAREHOUSE_ID")
secret_value = os.getenv("SECRET_KEY")
```

### JavaScript

```javascript
const warehouseId = process.env.WAREHOUSE_ID;
const secretValue = process.env.SECRET_KEY;
```

### `valueFrom` reference

The following table shows the value that `valueFrom` resolves to for each resource type:

| Resource type | Resolved value | Example |
| --- | --- | --- |
| [Databricks app](<apps_resource.md>) | App name | `my-app` |
| [Genie Agent](<genie.md>) | Space ID | `01ef1fa2b3c45678` |
| [Lakebase Autoscaling database](<lakebase.md>) | Endpoint path | `projects/my-project/branches/main/endpoints/ep123` |
| [Lakebase Provisioned database](<lakebase.md>) | Host | `postgres-host.example.com` |
| [Lakeflow job](<lakeflow.md>) | Job ID | `123456789` |
| [MLflow experiment](<mlflow.md>) | Experiment ID | `456789012` |
| [Model serving endpoint](<model_serving.md>) | Endpoint name | `my-serving-endpoint` |
| [Secret](<secrets.md>) | Decrypted secret value | *(the secret value)* |
| [SQL warehouse](<sql_warehouse.md>) | Warehouse ID | `a1b2c3d4e5f67890` |
| [Unity Catalog connection](<connections.md>) | Connection name | `my_connection` |
| [Unity Catalog table](<tables.md>) | Table full name | `catalog.schema.table` |
| [Unity Catalog volume](<uc_volumes.md>) | Volume path | `/Volumes/catalog/schema/volume` |
| [Unity Gateway model service](<unity_gateway.md>) | Model service full name | `catalog.schema.my_model_service` |
| [User-defined function](<functions.md>) | Function full name | `catalog.schema.my_function` |
| [AI Search index](<vector_search.md>) | Index full name | `catalog.schema.my_index` |

## Additional resources

- [Add resources to a Databricks app](<resources.md>)
- [Configure Databricks app execution with `app.yaml`](<app_runtime.md>)
- [Databricks Apps environment](<system_env.md>)
