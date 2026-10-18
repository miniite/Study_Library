---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/migrate_agent_to_apps/02_Manual_migration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate an agent from Model Serving to Databricks Apps - Manual migration

[← Requirements + Clone the migration template](<01_Requirements_Clone_the_migration_t.md>) · [overview ↑](<_index.md>) · section 2/2 of [Migrate an agent from Model Serving to Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Migrate your agent from a Model Serving endpoint to Databricks Apps for full control over agent code, configuration, and deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends using AI coding assistants to perform the migration. If you prefer to migrate without an AI coding assistant, the following high-level steps describe the process.

Important

These steps are a high-level overview and do not cover all migration scenarios, such as stateful agents, async vs. sync tradeoffs, Unity Catalog artifact access, or complex resource configurations.

Use an AI coding assistant to help with migration or see the [`migrate-from-model-serving` skill](https://github.com/databricks/app-templates/blob/main/agent-migration-from-model-serving/.claude/skills/migrate-from-model-serving/SKILL.md) in the template for more detailed information.

### Step 1. Download agent artifacts

1. Get the model name and version from your endpoint:

```bash
databricks serving-endpoints get <endpoint-name> --output json
```

1. Find `served_entities[0].entity_name` (model name) and `entity_version` in the response, then download the artifacts:

```bash
DATABRICKS_CONFIG_PROFILE=<profile> uv run --no-project \
  --with "mlflow[databricks]>=2.15.0" \
  python3 << 'EOF'
import mlflow
mlflow.set_tracking_uri("databricks")
mlflow.artifacts.download_artifacts(
    artifact_uri="models:/<model-name>/<version>",
    dst_path="./original_mlflow_model"
)
EOF
```

The downloaded folder contains:

- `MLmodel` — resource declarations for the original agent
- `code/` — the agent's Python source files
- `artifacts/` — optional configuration files and prompts
- `input_example.json` — a sample request for testing

### Step 2. Migrate agent code

Copy all Python files from `code/` to `agent_server/` and any artifacts from `artifacts/` to `agent_server/artifacts/`.

After moving files, update any relative imports and hardcoded file paths to reflect the new folder structure. Then rewrite `agent_server/agent.py` to use the pattern shown in Step 3.

### Step 3. Transform agent code

On Model Serving, agents use a class-based `ResponsesAgent` with `predict()` and `predict_stream()` methods. On Databricks Apps, the MLflow `AgentServer` serves module-level functions decorated with `@invoke()` and `@stream()`.

When you migrate, choose one of the following patterns:

- **Async (recommended)**: Uses Python `async def` and `await` to handle multiple requests concurrently. While one request waits for an LLM response, the server processes other requests.
- **Sync**: Keeps synchronous Python patterns from your Model Serving agent. Choose this for a minimal migration or if your code relies on synchronous-only libraries.

#### Model Serving (before)

The original class-based agent structure.

```python
from mlflow.pyfunc import ResponsesAgent, ResponsesAgentRequest, ResponsesAgentResponse

class MyAgent(ResponsesAgent):
  def predict(self, request: ResponsesAgentRequest, params=None) -> ResponsesAgentResponse:
    # Synchronous implementation
    ...
    return ResponsesAgentResponse(output=outputs)

  def predict_stream(self, request: ResponsesAgentRequest, params=None):
    # Synchronous generator
    for chunk in ...:
      yield ResponsesAgentStreamEvent(...)
```

#### Apps — async (recommended)

The primary agent logic lives in `streaming()`. The `non_streaming()` function collects its output and returns it as a single response.

```python
from mlflow.genai.agent_server import invoke, stream
from mlflow.types.responses import (
  ResponsesAgentRequest,
  ResponsesAgentResponse,
  ResponsesAgentStreamEvent,
)

@invoke()
async def non_streaming(request: ResponsesAgentRequest) -> ResponsesAgentResponse:
  # Async implementation - typically calls streaming() and collects results
  outputs = [
    event.item
    async for event in streaming(request)
    if event.type == "response.output_item.done"
  ]
  return ResponsesAgentResponse(output=outputs)

@stream()
async def streaming(request: ResponsesAgentRequest) -> AsyncGenerator[ResponsesAgentStreamEvent, None]:
  # Async generator
  async for event in ...:
    yield event
```

#### Apps — sync

Extract the class methods into decorated module-level functions with minimal structural changes.

```python
from mlflow.genai.agent_server import invoke, stream
from mlflow.types.responses import (
  ResponsesAgentRequest,
  ResponsesAgentResponse,
  ResponsesAgentStreamEvent,
)

@invoke()
def non_streaming(request: ResponsesAgentRequest) -> ResponsesAgentResponse:
  # Same sync logic from original predict(), extracted from the class
  ...
  return ResponsesAgentResponse(output=outputs)

@stream()
def streaming(request: ResponsesAgentRequest):
  # Same sync generator from original predict_stream(), extracted from the class
  for chunk in ...:
    yield ResponsesAgentStreamEvent(...)
```

### Step 4. Set up the app

1. Install dependencies. This resolves the dependencies in `pyproject.toml` and creates the `uv.lock` file that pins them for reproducible installs:

   ```bash
   uv sync
   ```
2. Run the quickstart script to configure authentication, create the MLflow experiment, and generate the `.env` file:

   ```bash
   uv run quickstart
   ```

Commit the generated `uv.lock` file so that Databricks Apps installs the same pinned dependencies when you deploy.

### Step 5. Test locally

Start the app server and verify the agent responds correctly before deploying.

Test with your original `input_example.json` using curl, then deploy after the agent responds as expected.

### Step 6. Configure resources

Model Serving agents declare resources in an `MLmodel` file. Databricks Apps agents declare resources in the `databricks.yml` configuration file using Declarative Automation Bundles.

See [Authentication for agents](<../agent_authentication/_index.md>).

Map your resource declarations to the equivalent Declarative Automation Bundles format:

| **MLmodel resource type** | **`databricks.yml` equivalent** | **Permission** |
| --- | --- | --- |
| `serving_endpoint` | `serving_endpoint` | `CAN_QUERY` |
| `lakebase` | `database` | `CAN_CONNECT_AND_CREATE` |
| `vector_search_index` | `uc_securable` (securable\_type: `TABLE`) | `SELECT` |
| `function` | `uc_securable` (securable\_type: `FUNCTION`) | `EXECUTE` |
| `table` | `uc_securable` (securable\_type: `TABLE`) | `SELECT` or `MODIFY` |
| `uc_connection` | `uc_securable` (securable\_type: `CONNECTION`) | `USE_CONNECTION` |
| `sql_warehouse` | `sql_warehouse` | `CAN_USE` |
| `genie_space` | `genie_space` | `CAN_RUN` |

### Step 7. Deploy the agent using Declarative Automation Bundles

Deploy your agent to Databricks Apps using [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>).

Before deploying, verify your folder structure looks like the following:

```
<working-directory>/
├── original_mlflow_model/    # Downloaded artifacts from Model Serving
│   ├── MLmodel
│   ├── code/
│   │   └── agent.py
│   ├── input_example.json
│   └── requirements.txt
│
└── <app-name>/               # New Databricks App (ready to deploy)
    ├── agent_server/
    │   ├── agent.py          # Migrated agent code
    │   └── ...
    ├── app.yaml
    ├── databricks.yml        # Bundle config with resources
    ├── pyproject.toml        # Python dependencies (uv)
    ├── uv.lock               # Pinned dependencies for reproducible installs
    └── ...
```

Note

Azure Databricks recommends `uv` (`pyproject.toml` + `uv.lock`) for Python dependency management, which provides faster installs and reproducible builds. When your app includes a `pyproject.toml` and `uv.lock` and no `requirements.txt`, Databricks Apps uses `uv` to install dependencies. `requirements.txt` remains supported: if one is present, it always takes precedence and Databricks Apps uses `pip` instead. See [Best practices for Databricks Apps](<../../19_Apps/best_practices.md>) and [Define Python dependencies with `uv`](<../../19_Apps/dependencies/_index.md>).

You must do two things: commit `uv.lock` **and** pin the interpreter with `requires-python = ">=3.12,<3.13"` in `pyproject.toml`. Databricks Apps uses `uv` only when `pyproject.toml` and `uv.lock` are both present, and `uv.lock` locks your package versions but does not choose the Python version. Without the interpreter pin, the Databricks Apps build image can pick a newer Python (such as 3.14) that has no prebuilt wheels for some agent dependencies. It then falls back to building those packages from source, and the build fails.

1. Validate the bundle configuration:

   ```bash
   databricks bundle validate
   ```
2. Deploy the bundle to your workspace (`bundle deploy` uploads the files but doesn't start the app):

   ```bash
   databricks bundle deploy
   ```
3. Start the app:

   ```bash
   databricks bundle run <app-resource-name>
   ```

## Additional resources

After migrating your agent, see:

- [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>)
- [Debug a custom code agent](<../debug_agent/_index.md>)
- [Authentication for agents](<../agent_authentication/_index.md>)
- [Agent skills for AI coding assistants](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/)
- [Configure networking for Databricks Apps](<../../19_Apps/networking/_index.md>)
