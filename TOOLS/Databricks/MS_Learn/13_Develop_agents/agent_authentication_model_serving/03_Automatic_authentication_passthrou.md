---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication_model_serving/03_Automatic_authentication_passthrou"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents (Model Serving) - Automatic authentication passthrough

[← Authenticate to legacy workspace MCP endpoints](<02_Authenticate_to_legacy_workspace_M.md>) · [On-behalf-of-user authentication →](<04_On_behalf_of_user_authentication.md>) · section 3/5 of [Authentication for agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about authentication methods for agents accessing Databricks and external resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic authentication passthrough is the simplest way to access Databricks-managed resources. Declare resource dependencies when logging the agent, and Databricks automatically provisions, rotates, and manages short-lived credentials when the agent is deployed.

This authentication behavior is similar to the "Run as owner" behavior for Databricks dashboards. Downstream resources, such as Unity Catalog tables, are accessed using the credentials of a service principal with least-privilege access to only the resources the agent needs.

### How automatic authentication passthrough works

When an agent is served behind an endpoint using automatic authentication passthrough, Databricks performs the following steps:

1. **Permission verification**: Databricks verifies that the endpoint creator can access all dependencies specified during agent logging.
2. **Service principal creation and grants**: A service principal is created for the agent model version and is automatically granted read access to agent resources.

   Note

   The system-generated service principal does not appear in API or UI listings. If the agent model version is removed from the endpoint, the service principal is also deleted.
3. **Credential provisioning and rotation**: Short-lived credentials (an [M2M OAuth token](<../../23_Developers/auth.md#auth-types>)) for the service principal are injected into the endpoint, allowing agent code to access Databricks resources. Databricks also rotates the credentials, ensuring that your agent has continued, secure access to dependent resources.

### Supported resources for automatic authentication passthrough

The following table lists the Databricks resources that support automatic authentication passthrough and the permissions the endpoint creator must have when deploying the agent.

Note

Unity Catalog resources also require `USE SCHEMA` on the parent schema and `USE CATALOG` on the parent catalog.

| Resource type | Permission | Minimum MLflow version |
| --- | --- | --- |
| SQL Warehouse | `Use Endpoint` | 2.16.1 or above |
| Model Serving endpoint | `Can Query` | 2.13.1 or above |
| Unity Catalog Function | `EXECUTE` | 2.16.1 or above |
| Genie Agent | `Can Run` | 2.17.1 or above |
| AI Search index | `Can Use` | 2.13.1 or above |
| Unity Catalog Table | `SELECT` | 2.18.0 or above |
| Unity Catalog Connection | `Use Connection` | 2.17.1 or above |
| Lakebase | `databricks_superuser` | 3.3.2 or above |

### Implement automatic authentication passthrough

To enable automatic authentication passthrough, specify dependent resources when you [log the agent](<../log_agent/_index.md>). Use the `resources` parameter of the [`log_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model) API:

Note

Remember to log all downstream dependent resources, too. For example, if you log a Genie Agent, you must also log its tables, SQL Warehouses, and Unity Catalog functions.

```python
import mlflow
from mlflow.models.resources import (
  DatabricksVectorSearchIndex,
  DatabricksServingEndpoint,
  DatabricksSQLWarehouse,
  DatabricksFunction,
  DatabricksGenieSpace,
  DatabricksTable,
  DatabricksUCConnection,
  DatabricksApp,
  DatabricksLakebase
)

with mlflow.start_run():
  logged_agent_info = mlflow.pyfunc.log_model(
    python_model="agent.py",
    artifact_path="agent",
    input_example=input_example,
    example_no_conversion=True,
    # Specify resources for automatic authentication passthrough
    resources=[
      DatabricksVectorSearchIndex(index_name="prod.agents.databricks_docs_index"),
      DatabricksServingEndpoint(endpoint_name="databricks-meta-llama-3-3-70b-instruct"),
      DatabricksServingEndpoint(endpoint_name="databricks-bge-large-en"),
      DatabricksSQLWarehouse(warehouse_id="your_warehouse_id"),
      DatabricksFunction(function_name="ml.tools.python_exec"),
      DatabricksGenieSpace(genie_space_id="your_genie_space_id"),
      DatabricksTable(table_name="your_table_name"),
      DatabricksUCConnection(connection_name="your_connection_name"),
      DatabricksApp(app_name="app_name"),
      DatabricksLakebase(database_instance_name="lakebase_instance_name"),
    ]
  )
```
