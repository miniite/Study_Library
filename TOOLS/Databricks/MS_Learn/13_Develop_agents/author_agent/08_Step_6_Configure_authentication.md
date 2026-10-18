---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/08_Step_6_Configure_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Step 6. Configure authentication

[← Step 5. Run the agent app locally](<07_Step_5_Run_the_agent_app_locally.md>) · [Step 8. Deploy the agent to Databricks Apps →](<09_Step_8_Deploy_the_agent_to_Databri.md>) · section 8/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your agent needs authentication to access Azure Databricks resources. Databricks Apps provides two authentication methods: app authorization (service principal) and user authorization (on-behalf-of-user). You can configure either one through the workspace UI or declaratively in `databricks.yml` with Declarative Automation Bundles. The agent templates ship with a `databricks.yml`, so that path is the default when you start from a template.

For the complete reference, including all supported resource types, permission values, and an end-to-end `databricks.yml` walkthrough, see [Authentication for agents](<../agent_authentication/_index.md>).

### App authorization (default)

App authorization uses a service principal that Azure Databricks automatically creates for your app. All users share the same permissions.

Declare every resource the agent uses under `resources.apps.<app>.resources` in `databricks.yml`. Deploy the bundle to grant the service principal the declared permissions:

```yaml
resources:
  apps:
    agent_openai_agents_sdk:
      name: 'agent-openai-agents-sdk'
      source_code_path: ./
      config:
        command: ['uv', 'run', 'start-app']
        env:
          - name: MLFLOW_TRACKING_URI
            value: 'databricks'
          - name: MLFLOW_REGISTRY_URI
            value: 'databricks-uc'
          - name: MLFLOW_EXPERIMENT_ID
            value_from: 'experiment'
      resources:
        - name: 'experiment'
          experiment:
            experiment_id: '<experiment-id>'
            permission: 'CAN_EDIT'
        - name: 'llm'
          serving_endpoint:
            name: 'databricks-claude-sonnet-4-5'
            permission: 'CAN_QUERY'
```

```bash
databricks bundle deploy
databricks bundle run agent_openai_agents_sdk
```

For the full list of resource types, see [App authorization](<../agent_authentication/02_App_authorization.md#app-authorization>).

### User authorization

User authorization lets your agent act with each user's individual permissions. Use this when you need per-user access control or audit trails.

Add this code to your agent:

```python
from agent_server.utils import get_user_workspace_client

# In your agent code (inside @invoke or @stream)
user_workspace = get_user_workspace_client()

# Access resources with the user's permissions
response = user_workspace.serving_endpoints.query(name="my-endpoint", inputs=inputs)
```

Important

Initialize `get_user_workspace_client()` inside your `@invoke` or `@stream` functions, not during app startup. User credentials only exist when handling a request.

Configure which Azure Databricks APIs the agent can call on the user's behalf by adding scopes under `user_api_scopes` on the app in `databricks.yml`:

```yaml
resources:
  apps:
    agent_openai_agents_sdk:
      name: 'agent-openai-agents-sdk'
      source_code_path: ./
      user_api_scopes:
        - sql
        - genie
        - model-serving
```

```bash
databricks bundle deploy
databricks bundle run agent_openai_agents_sdk
```

For the list of available scopes and complete setup instructions, see [User authorization](<../agent_authentication/03_User_authorization.md#user-authorization>).

## Step 7. Evaluate the agent

The template includes agent evaluation code. See `agent_server/evaluate_agent.py` for more information. Evaluate the relevance and safety of your agent's responses by running the following in a terminal:

```bash
uv run agent-evaluate
```
