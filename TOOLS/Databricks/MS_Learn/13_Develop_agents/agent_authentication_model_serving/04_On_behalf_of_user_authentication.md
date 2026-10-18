---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication_model_serving/04_On_behalf_of_user_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents (Model Serving) - On-behalf-of-user authentication

[← Automatic authentication passthrough](<03_Automatic_authentication_passthrou.md>) · [Manual authentication →](<05_Manual_authentication.md>) · section 4/5 of [Authentication for agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about authentication methods for agents accessing Databricks and external resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

On-behalf-of-user (OBO) authentication lets an agent act as the Databricks user who runs the query. This provides:

- Per-user access to sensitive data
- Fine-grained data controls enforced by Unity Catalog
- Security tokens are restricted ("downscoped") to only the APIs your agent declares, reducing risk of misuse

### Requirements

- On-behalf-of-user authentication requires MLflow 2.22.1 and above.
- On-behalf-of-user authentication is disabled by default and must be enabled by a workspace admin. Review the [security considerations](#obo-security-considerations) before enabling this feature.

### OBO supported resources

On Model Serving endpoints, agents with OBO authentication can only access the Databricks resources listed in the following table. Resources not listed here, such as Unity Catalog Volumes (file upload/download), are not supported for OBO on Model Serving.

Note

If your agent requires OBO access to a broader set of resources, Databricks recommends deploying your agent on [Databricks Apps](<../author_agent/_index.md>), which supports additional OAuth scopes. See [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

| Databricks resource | Compatible clients |
| --- | --- |
| AI Search Index | `databricks_langchain.VectorSearchRetrieverTool`, `databricks_openai.VectorSearchRetrieverTool`, `VectorSearchClient` |
| Model Serving Endpoint | `databricks.sdk.WorkspaceClient` |
| SQL Warehouse | `databricks.sdk.WorkspaceClient` |
| UC Connections | `databricks.sdk.WorkspaceClient` |
| UC Tables and Functions | `databricks.sdk.WorkspaceClient` (To access UC tables you must use SQL queries using [SQL Statement Execution API](https://docs.databricks.com/api/statement-execution/v1/statement-execution)) |
| Genie Agent | `databricks.sdk.WorkspaceClient` (recommended), `databricks_langchain.GenieAgent`, or `databricks_ai_bridge.GenieAgent` |
| Model Context Protocol (MCP) | `databricks_mcp.DatabricksMCPClient` |

### Implement OBO authentication

To enable on-behalf-of-user authentication, complete the following steps:

1. Update SDK calls to specify that resources are accessed on behalf of the end user.
2. Update agent code to initialize OBO access inside the `predict` function, not in `__init__`, because the user identity is only known at runtime.
3. When logging the agent for deployment, declare the Databricks REST API scopes that the agent requires.

The following snippets demonstrate how to configure on-behalf-of-user access to different Databricks resources. When initializing tools, handle permission errors gracefully by wrapping initialization in a `try-except` block.

#### AI Search Retriever Tool

```python
from databricks.sdk import WorkspaceClient
from databricks_ai_bridge import ModelServingUserCredentials
from databricks_langchain import VectorSearchRetrieverTool

# Configure a Databricks SDK WorkspaceClient to use on behalf of end
# user authentication
user_client = WorkspaceClient(credentials_strategy = ModelServingUserCredentials())

vector_search_tools = []
# Exclude exception handling if the agent should fail
# when users lack access to all required Databricks resources
try:
  tool = VectorSearchRetrieverTool(
    index_name="<index_name>",
    description="...",
    tool_name="...",
    workspace_client=user_client # Specify the user authorized client
    )
    vector_search_tools.append(tool)
except Exception as e:
    _logger.debug("Skipping adding tool as user does not have permissions")
```

#### AI Search Client

```python
from databricks.vector_search.client import VectorSearchClient
from databricks.vector_search.utils import CredentialStrategy

# Configure a VectorSearch Client to use on behalf of end
# user authentication
user_authenticated_vsc = VectorSearchClient(credential_strategy=CredentialStrategy.MODEL_SERVING_USER_CREDENTIALS)
# Exclude exception handling if the agent should fail when
# users lack access to all required Databricks resources
try:
  vs_index = user_authenticated_vsc.get_index(endpoint_name="endpoint_name", index_name="index_name")
  ...
except Exception as e:
  _logger.debug("Skipping Vector Index because user does not have permissions")
```

#### MCP

```python
from databricks.sdk import WorkspaceClient
from databricks_ai_bridge import ModelServingUserCredentials
from databricks_mcp import DatabricksMCPClient

# Configure a Databricks SDK WorkspaceClient to use on behalf of end
# user authentication
user_client = WorkspaceClient(credentials_strategy=ModelServingUserCredentials())

mcp_client = DatabricksMCPClient(
    server_url="<mcp_server_url>",
    workspace_client=user_client, # Specify the user client here
  )
```

#### Model Serving Endpoint

```python
from databricks.sdk import WorkspaceClient
from databricks_ai_bridge import ModelServingUserCredentials

# Configure a Databricks SDK WorkspaceClient to use on behalf of end
# user authentication
user_client = WorkspaceClient(credentials_strategy=ModelServingUserCredentials())

# Exclude exception handling if the agent should fail
# when users lack access to all required Databricks resources
try:
  user_client.serving_endpoints.query("endpoint_name", input="")
except Exception as e:
  _logger.debug("Skipping Model Serving Endpoint due to no permissions")
```

#### UC Connections

```python
import requests
from databricks.sdk import WorkspaceClient
from databricks_ai_bridge import ModelServingUserCredentials

# Configure a Databricks SDK WorkspaceClient to use on behalf of end
# user authentication
user_client = WorkspaceClient(credentials_strategy=ModelServingUserCredentials())

response = requests.post(
  f"{user_client.config.host}/api/2.0/unity-catalog/connections/connection_name/proxy/api/v1/resource",
  headers={
    **user_client.config.authenticate(),
    "Content-Type": "application/json",
  },
  json={"key": "value"},
)
```

#### Genie Agents (WorkspaceClient)

```python
from databricks_langchain.genie import GenieAgent
from databricks.sdk import WorkspaceClient
from databricks_ai_bridge import ModelServingUserCredentials

# Configure a Databricks SDK WorkspaceClient to use on behalf of end
# user authentication
user_client = WorkspaceClient(credentials_strategy=ModelServingUserCredentials())

genie_agent = GenieAgent(
    genie_space_id="space-id",
    genie_agent_name="Genie",
    description="This Genie Agent has access to sales data in Europe",
    client=user_client
)

# Use the Genie SDK methods available through WorkspaceClient
try:
    response = agent.invoke("Your query here")
except Exception as e:
    _logger.debug("Skipping Genie due to no permissions")
```

#### Genie Agents (LangChain)

```python
from databricks.sdk import WorkspaceClient
from databricks_ai_bridge import ModelServingUserCredentials
from databricks_langchain.genie import GenieAgent

# Configure a Databricks SDK WorkspaceClient to use on behalf of end
# user authentication
user_client = WorkspaceClient(credentials_strategy=ModelServingUserCredentials())

genie_agent = GenieAgent(
    genie_space_id="<genie_space_id>",
    genie_agent_name="Genie",
    description="Genie_description",
    client=user_client, # Specify the user client here
  )
```

### Initialize the agent in the predict function

Because the user's identity is only known at query time, you must access OBO resources inside `predict` or `predict_stream`, not in the agent's `__init__` method. This ensures that resources are isolated between invocations.

```python
from mlflow.pyfunc import ResponsesAgent

class OBOResponsesAgent(ResponsesAgent):
  def initialize_agent():
    user_client = WorkspaceClient(
      credentials_strategy=ModelServingUserCredentials()
    )
    system_authorized_client = WorkspaceClient()
    ### Use the clients above to access resources with either system or user authentication

  def predict(
    self, request
  ) -> ResponsesAgentResponse:
    agent = initialize_agent() # Initialize the Agent in Predict

    agent.predict(request)
    ...
```

#### Declare REST API scopes when logging the agent

When you log your OBO agent for deployment, you must list the Databricks REST API scopes that your agent calls on the user's behalf. This ensures the agent follows the principle of least privilege: tokens are restricted to just the APIs your agent requires, reducing the chance of unauthorized actions or token misuse.

On Model Serving endpoints, you can only use scopes that correspond to the [OBO supported resources](#obo-supported-resources) listed above.

To enable on-behalf-of-user authentication, pass an MLflow `AuthPolicy` to [`log_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model):

```python
import mlflow
from mlflow.models.auth_policy import AuthPolicy, SystemAuthPolicy, UserAuthPolicy
from mlflow.models.resources import DatabricksServingEndpoint

# System policy: resources accessed with system credentials
system_policy = SystemAuthPolicy(
    resources=[DatabricksServingEndpoint(endpoint_name="my_endpoint")]
)

# User policy: API scopes for OBO access
user_policy = UserAuthPolicy(api_scopes=[
    "model-serving",
    "ai-search"
])

# Log the agent with both policies
with mlflow.start_run():
    mlflow.pyfunc.log_model(
        name="agent",
        python_model="agent.py",
        auth_policy=AuthPolicy(
            system_auth_policy=system_policy,
            user_auth_policy=user_policy
        )
    )
```

### OBO authentication for OpenAI clients

For agents that use the OpenAI client, use the Databricks SDK to authenticate automatically during deployment. Databricks SDK has a wrapper for constructing the OpenAI client with authentication automatically configured, [`get_open_ai_client()`](https://databricks-sdk-py.readthedocs.io/en/stable/workspace/serving/serving_endpoints.html#databricks.sdk.service.serving.ServingEndpointsExt.get_open_ai_client):

```python
% pip install databricks-sdk[openai]
```

```python
from databricks.sdk import WorkspaceClient
def openai_client(self):
  w = WorkspaceClient()
  return w.serving_endpoints.get_open_ai_client()
```

Then specify the Model Serving endpoint in `resources` to automatically authenticate at deployment time.

### OBO security considerations

Consider the following security considerations before enabling on-behalf-of-user authentication with agents.

**Expanded resource access**: Agents can access sensitive resources on behalf of users. While scopes restrict APIs, endpoints might allow more actions than your agent explicitly requests. For example, the `model-serving` API scope grants an agent permission to run a serving endpoint on behalf of the user. However, the serving endpoint can access additional API scopes that the original agent isn't authorized to use.

### OBO example notebooks

The following notebook shows you how to create an agent with AI Search using on-behalf-of-user authorization.

#### On Behalf of User Authorization with AI Search

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/agents-obo-example.html)

The following notebook shows you how to create an agent that supports SQL execution on a SQL Warehouse using on-behalf-of-user authorization. This enables the agent to securely invoke Unity Catalog functions using user credentials.

Note

This is currently the recommended way to execute UC Functions with OBO, as Serverless Spark Execution with OBO is not yet supported.

#### On Behalf of User Authorization with SQL Execution

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/agents-sql-obo-example.html)
