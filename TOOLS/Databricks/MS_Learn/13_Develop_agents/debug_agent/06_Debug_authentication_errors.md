---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/debug_agent/06_Debug_authentication_errors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug a custom code agent - Debug authentication errors

[← Debug runtime errors](<05_Debug_runtime_errors.md>) · [Debug memory and storage issues →](<07_Debug_memory_and_storage_issues.md>) · section 6/7 of [Debug a custom code agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to debug common issues when deploying agents on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/debug-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Agents deployed to Apps

OAuth token authentication required

### OAuth token authentication required

You must use a Databricks OAuth token to query agents deployed to Apps. Using a Personal Access Token (PAT) results in a 302 redirect error.

To get an OAuth token:

```bash
databricks auth token
```

Use the token in requests to your deployed app:

```bash
TOKEN=$(databricks auth token | jq -r '.access_token')
curl -X POST <app-url>/invocations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"input": [{"role": "user", "content": "hello"}]}'
```

Resource permission errors

### Resource permission errors

When your agent cannot access workspace resources, verify the resource is properly configured in `databricks.yml`. Each resource type requires specific permissions:

| **Error** | **Cause** | **Solution** |
| --- | --- | --- |
| Permission denied on Genie Agent | Missing `genie_space` resource | Add a `genie_space` resource with `permission: 'CAN_RUN'` |
| AI Search index not accessible | Missing `uc_securable` resource for the index | Add a `uc_securable` resource with `securable_type: 'TABLE'` and `permission: 'SELECT'` |
| Unity Catalog function execution denied | Missing `uc_securable` resource for the function | Add a `uc_securable` resource with `securable_type: 'FUNCTION'` and `permission: 'EXECUTE'` |
| Serving endpoint access denied | Missing `serving_endpoint` resource | Add a `serving_endpoint` resource with `permission: 'CAN_QUERY'` |
| SQL warehouse access denied | Missing `sql_warehouse` resource | Add a `sql_warehouse` resource with `permission: 'CAN_USE'` |

Example resource configuration in `databricks.yml`:

```yaml
resources:
  apps:
    my_agent:
      name: 'agent-my-app'
      resources:
        - name: 'my_genie_space'
          genie_space:
            space_id: '01234567890abcdef01234567890abcd'
            permission: 'CAN_RUN'
        - name: 'my_vector_index'
          uc_securable:
            securable_full_name: 'catalog.schema.index_name'
            securable_type: 'TABLE'
            permission: 'SELECT'
```

Custom MCP server permissions

### Custom MCP server permissions

If your agent connects to a custom MCP server running as a Databricks app, you must manually grant permissions since apps are not yet supported as resource dependencies in `databricks.yml`.

```bash
# Get your agent app's service principal
AGENT_SP=$(databricks apps get <agent-app-name> --output json | jq -r '.service_principal_name')

# Grant permission on the MCP server app
databricks apps update-permissions <mcp-server-app-name> \
  --json "{\"access_control_list\": [{\"service_principal_name\": \"$AGENT_SP\", \"permission_level\": \"CAN_USE\"}]}"
```

### Agents on Model Serving (legacy)

If your deployed agent encounters authentication errors while accessing resources such as AI Search indexes or LLM endpoints, verify that it was logged with the necessary resources for automatic authentication passthrough. See [Automatic authentication passthrough](<../agent_authentication_model_serving/03_Automatic_authentication_passthrou.md#automatic-authentication-passthrough>).

To inspect the logged resources, run the following in a notebook:

```python
%pip install -U mlflow[databricks]==2.20.2
%restart_python

import mlflow
mlflow.set_registry_uri("databricks-uc")

# Replace with the model name and version of your deployed agent
agent_registered_model_name = ...
agent_model_version = ...

model_uri = f"models:/{agent_registered_model_name}/{agent_model_version}"
agent_info = mlflow.models.Model.load(model_uri)
print(f"Resources logged for agent model {model_uri}:", agent_info.resources)
```

To re-add missing or incorrect resources, log the agent and deploy it again.

If you use manual authentication for resources, verify that environment variables are correctly set. Manual settings override any automatic authentication configurations. See [Manual authentication](<../agent_authentication_model_serving/05_Manual_authentication.md#manual-authentication>).
