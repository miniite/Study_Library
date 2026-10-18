---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_llms/01_Query_an_agent_that_uses_DurableAg"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query agents deployed on Azure Databricks - Query an agent that uses `DurableAgentServer`

[← overview](<_index.md>) · [Query an agent that uses the legacy MLflow `AgentServer` →](<02_Query_an_agent_that_uses_the_legac.md>) · section 1/3 of [Query agents deployed on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Query agents on Databricks: DurableAgentServer agents through the invocation API, legacy AgentServer agents through the Responses API, and Model Serving agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms](https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agents that use [`DurableAgentServer`](<../agent_server/_index.md>) serve the invocation API. Agents that you create with the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) use `DurableAgentServer`, and `agentbricks deploy` deploys them to [Agent Runtime](<../agent_runtime.md>) as an app named `agent-bricks-<name>`. Each request to the API starts one run of your agent, called an invocation.

| Endpoint | Description |
| --- | --- |
| `POST /api/invocations` | Starts an invocation. By default, the request waits and returns the result. Set `stream` to receive events as they happen, or `background` to return immediately. |
| `GET /api/invocations/<id>` | Returns the status of an invocation and, after it completes, its output. |
| `GET /api/invocations/<id>/events?after=<event-id>` | Streams the stored events that come after `<event-id>`. Use this endpoint to reconnect to a stream. |

### Request body

The request body for `POST /api/invocations` accepts the following fields. The server rejects requests that contain other fields.

| Field | Description |
| --- | --- |
| `id` | Required. A UUID that you generate for each invocation. The server treats the ID as an idempotency key: resending the same request with the same ID returns the existing invocation instead of running the agent again. Reusing an ID for a different request returns a `409` error. |
| `session_id` | The conversation that the invocation belongs to. Invocations that share a session ID run one at a time, in order. Agents generated from the CLI templates require this field. |
| `input` | The input for your agent. Agents generated from the CLI templates accept a list of messages, or an object with a `messages` list. |
| `stream` | Set to `true` to receive events as Server-Sent Events (SSE). |
| `background` | Set to `true` to return a `202` response immediately with a status URL, and then poll for the result. |

Your agent's handler defines the structure of `input`. Agents generated from the CLI templates read the following fields when `input` is an object:

| Field | Description |
| --- | --- |
| `messages` | The conversation turns to send to the agent. |
| `actor` | The identity whose long-term memory the agent reads and writes. If you don't pass an `actor`, the agent uses the session ID, so memories don't carry over to a new session. Set `actor` from your application's signed-in user, not from text that the user types. |
| `model` | The model to use for this invocation, instead of the model set in the agent code. |
| `resume` | The response to an agent that paused for human input, such as approval of a tool call. When an agent pauses, the invocation's `status` is `interrupted`. Send `resume` in a new invocation with the same `session_id` to continue. |

To let the agent recall what it learned about a user across sessions, pass the user's ID as `actor`:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "session_id": "support-case-123",
  "input": {
    "messages": [{ "role": "user", "content": "What does Databricks do?" }],
    "actor": "user-42"
  }
}
```

#### Agent Bricks

To test a deployed agent from your terminal, use `agentbricks endpoint invoke`. The command looks up the app and authenticates with your CLI profile.

```bash
agentbricks --profile <profile> endpoint invoke agent-bricks-<name> \
  --path /api/invocations \
  --json "{\"id\":\"$(uuidgen)\",\"session_id\":\"$(uuidgen)\",\"input\":[{\"role\":\"user\",\"content\":\"Hello\"}]}"
```

To stream the response, add `"stream":true` to the JSON body and pass `--sse`. To test the agent while it runs locally with `agentbricks dev`, replace the app name with `--url http://localhost:8000`.

#### REST API

1. Get the app URL. The **URL** field in the output is the base URL for the invocations API.

   ```bash
   agentbricks --profile <profile> deployments get agent-bricks-<name>
   ```
2. Get an OAuth token for your profile. The output contains the token in the `access_token` field.

   ```bash
   databricks auth token --profile <profile>
   ```
3. Send a request:

   ```bash
   curl --request POST \
     --url <app-url>/api/invocations \
     --header 'Authorization: Bearer <OAuth token>' \
     --header 'content-type: application/json' \
     --data '{
       "id": "550e8400-e29b-41d4-a716-446655440000",
       "session_id": "support-case-123",
       "input": [{ "role": "user", "content": "What does Databricks do?" }]
     }'
   ```

The response contains the invocation `id`, its `status`, and an `output` field with the value that your agent returns. The server doesn't require an output schema: your handler can return any JSON-serializable value. Agents generated from the CLI templates return an object with the following fields:

- `output`: the messages that the agent produced in this invocation.
- `status`: `completed`, or `interrupted` if the agent paused for human input.

#### Python

The following example uses the Databricks SDK to look up the app URL and generate an OAuth token, and then calls the invocations API. The `WorkspaceClient` must use OAuth authentication.

```python
import uuid

import requests
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
app_url = w.apps.get("agent-bricks-<name>").url
session_id = str(uuid.uuid4())

response = requests.post(
    f"{app_url}/api/invocations",
    headers=w.config.authenticate(),
    json={
        "id": str(uuid.uuid4()),
        "session_id": session_id,
        "input": [{"role": "user", "content": "What does Databricks do?"}],
    },
)
response.raise_for_status()
print(response.json()["output"])
```

To continue the conversation, send the next message with the same `session_id` and a new `id`.

### Stream, run in the background, and reconnect

- **Stream**: Set `"stream": true`. The response is an SSE stream that includes `run.started` and `run.completed` (or `run.failed`) events, plus the events your agent emits, such as `delta` events with streamed text. Each event has an ID.
- **Run in the background**: Set `"background": true`. The server returns a `202` response with a `status_url`. Poll `GET /api/invocations/<id>` until the status is `completed`. If you also set `"stream": true`, the response includes an `events_url` that you can read events from.
- **Reconnect**: If a stream disconnects, call `GET /api/invocations/<id>/events?after=<event-id>` with the ID of the last event that you received.

The following Python example streams a response:

```python
with requests.post(
    f"{app_url}/api/invocations",
    headers=w.config.authenticate(),
    json={
        "id": str(uuid.uuid4()),
        "session_id": session_id,
        "input": [{"role": "user", "content": "Summarize our last conversation."}],
        "stream": True,
    },
    stream=True,
) as response:
    response.raise_for_status()
    for line in response.iter_lines(decode_unicode=True):
        if line.startswith("data: "):
            print(line[len("data: "):])
```

If you deploy the agent with more than one instance, send the session ID in an `X-Routing-Key` header to route all requests in a session to the same instance.
