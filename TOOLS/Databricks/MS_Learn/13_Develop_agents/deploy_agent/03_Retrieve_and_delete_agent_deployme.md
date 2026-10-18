---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deploy_agent/03_Retrieve_and_delete_agent_deployme"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy an agent for AI applications (Model Serving) - Retrieve and delete agent deployments

[← Deploy agents using `deploy()`](<02_Deploy_agents_using_deploy.md>) · [Networking for agent deployments →](<04_Networking_for_agent_deployments.md>) · section 3/5 of [Deploy an agent for AI applications (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to deploy an agent for your AI application on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Retrieve or manage existing agent deployments. See [Databricks Agents Python API](https://api-docs.databricks.com/python/databricks-agents/latest/databricks_agent_framework.html#databricks.agents.get_deployments).

```python
from databricks.agents import list_deployments, get_deployments, delete_deployment

# Print all current deployments
deployments = list_deployments()
print(deployments)

# Get the deployment for a specific agent model name and version
agent_model_name = ""    # Set to your Unity Catalog model name
agent_model_version = 1  # Set to your agent model version
deployment = get_deployments(model_name=agent_model_name, model_version=agent_model_version)

# List all deployments
all_deployments = list_deployments()

# Delete an agent deployment
delete_deployment(model_name=agent_model_name, model_version=agent_model_version)
```

## Authentication for dependent resources

Agents often need to authenticate to other resources to complete tasks when they are deployed. For example, an agent may need to access an AI Search index to query unstructured data.

For information about authentication methods, including when to use them and how to set them up, see [Authentication for agents (Model Serving)](<../agent_authentication_model_serving/_index.md>).
