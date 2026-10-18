---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/non_conversational_agents/02_Set_up_the_service_principal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Non-conversational AI agents using MLflow - Set up the service principal

[← Requirements](<01_Requirements.md>) · [Build the non-conversational agent →](<03_Build_the_non_conversational_agent.md>) · section 2/10 of [Non-conversational AI agents using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Build non-conversational agents that process structured inputs and provide specific outputs without maintaining conversation state using Custom Agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Non-conversational agents do not support automatic authentication passthrough to write traces from Model Serving. Instead, you must implement custom MLflow 3 tracing integration and handle authentication manually using a service principal.

1. Create a [service principal](<../../25_Administration/manage_service_principals/_index.md>) with [OAuth credentials](<../../23_Developers/oauth_m2m/_index.md>), and [grant it user access to your workspace](<../../25_Administration/manage_service_principals/02_Assign_a_service_principal_to_a_wo.md#assign-a-service-principal-to-a-workspace>).
2. Store credentials in a secret scope.

```python
# TODO: Configuration constants - After running this cell, set these values for your environment

dbutils.widgets.text("catalog", "main")
dbutils.widgets.text("schema", "default")
dbutils.widgets.text("secret_scope", "")
dbutils.widgets.dropdown("clean_up_resources", "False", ["True", "False"])
```

```python
CATALOG = dbutils.widgets.get("catalog")
SCHEMA = dbutils.widgets.get("schema")
SECRET_SCOPE = dbutils.widgets.get("secret_scope")
CLEAN_UP_RESOURCES = dbutils.widgets.get("clean_up_resources")
```

```python
from databricks.sdk import WorkspaceClient

workspace = WorkspaceClient()
DATABRICKS_HOST = workspace.config.host  # Your workspace URL
```

If you have not yet stored your service principal's OAuth client ID and client secret as Databricks secrets, uncomment the following code and replace the values with your service principal's ID and secret. You can also [create the secrets using the Databricks CLI](<../../26_Security_compliance/secrets/03_Manage_secrets.md#create-a-secret>).

```python
# TODO: Store your service principal ID and secret.

# workspace.secrets.put_secret(SECRET_SCOPE, "client_id", string_value ="<YOUR_SERVICE_PRINCIPAL_CLIENT_ID>")
# workspace.secrets.put_secret(SECRET_SCOPE, "client_secret", string_value ="<YOUR_SERVICE_PRINCIPAL_CLIENT_SECRET>")
```

Configure the [MLflow experiment](<../../15_Machine_learning/experiments/01_Create_workspace_experiment.md#create-workspace-experiment>):

- Create the experiment if it does not exist.
- Grant the service principal `CAN_EDIT` permissions to the experiment.

```python
# MLflow experiment to capture traces
EXPERIMENT_NAME = "/Workspace/Shared/non-conversational"

# LLM Configuration
LLM_MODEL = "databricks-claude-sonnet-4-5"  # Change this to use different models

# Model and endpoint names - do not need to be changed
MODEL_NAME = "document_analyzer"
ENDPOINT_NAME = "document_analyzer_agent"
REGISTERED_MODEL_NAME = f"{CATALOG}.{SCHEMA}.{MODEL_NAME}"

from databricks.sdk import WorkspaceClient
from databricks.sdk.service.ml import ExperimentAccessControlRequest
from databricks.sdk.service.iam import PermissionLevel
import mlflow

# Set experiment and get the experiment object directly
experiment = mlflow.set_experiment(EXPERIMENT_NAME)
experiment_id = experiment.experiment_id

# Fetch the service principal client_id from secret scope
client_id = dbutils.secrets.get(scope=SECRET_SCOPE, key="client_id")

# Set permissions for the SPN which will later write the traces from the serving endpoint
workspace = WorkspaceClient()
# Set CAN_EDIT permissions for the service principal
workspace.experiments.set_permissions(
    experiment_id=experiment_id,
    access_control_list=[
        ExperimentAccessControlRequest(
            service_principal_name=client_id,
            permission_level=PermissionLevel.CAN_EDIT
        )
    ]
)

print(f"✓ CAN_EDIT permissions granted to SPN {client_id[:8]}... for experiment: {experiment_id}")
```

### Input and output format

Unlike conversational agents that use flexible chat message formats, non-conversational agents require structured Pydantic models for inputs and outputs:

1. Create input schemas with all required fields for task execution.
2. Include trace metadata (`trace_id`, `span_id`) in output schemas to enable feedback logging.
3. Design outputs that provide detailed reasoning or chain-of-thought explanations when appropriate.
4. Validate schemas during development to catch errors before deployment.

#### Input format (`AgentInput`)

```json
{
  "document_text": "Document content to analyze...",
  "questions": [
    { "text": "Do the documents contain a balance sheet?" },
    { "text": "Do the documents contain an income statement?" },
    { "text": "Do the documents contain a cash flow statement?" }
  ]
}
```

#### Output format (`AgentOutput`)

```json
{
  "results": [
    {
      "question_text": "Do the documents contain a balance sheet?",
      "answer": "Yes",
      "chain_of_thought": "Detailed reasoning for the answer...",
      "span_id": "abc123def456"
    }
  ],
  "trace_id": "tr-xyz789abc123"
}
```

- **Structured Input**: Users provide both document text and questions in a single request
- **Detailed Reasoning**: Each answer includes step-by-step chain of thought
- **Traceability**: Response includes `trace_id` and `span_id` for feedback collection
