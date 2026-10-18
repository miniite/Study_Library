---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/rest_api_proxy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/rest-api-proxy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Call REST APIs directly from agent code

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/rest-api-proxy)

<!-- explainer:start -->
> **From Microsoft Learn** - Call REST APIs directly from AI agent code on Databricks using the Unity Catalog connections proxy endpoint with the external service's own client SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/rest-api-proxy](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/rest-api-proxy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the [Unity Catalog connections proxy endpoint](<../06_Data_guides/http/_index.md>) with the external service's own client SDK to call REST APIs directly from agent code. Point the SDK's base URL to the proxy endpoint and use your Azure Databricks token as the API key. Azure Databricks authenticates the request and automatically injects the external service's credentials from the Unity Catalog connection. Your code doesn't handle the external service's tokens directly.

## Requirements

- Python 3.12 and [workspace sign-in](<use_mcp_tools/_index.md>).
- A Unity Catalog [HTTP connection](<../06_Data_guides/http/_index.md>) for the external service. The proxy endpoint uses this connection to authenticate and inject the service's credentials.
- `USE CONNECTION` on the connection object.

## OpenAI

Use `DatabricksOpenAI` to route calls to external OpenAI through the Unity Catalog connections proxy. First, create a Unity Catalog HTTP connection using your OpenAI API key stored as a [Databricks secret](<../26_Security_compliance/secrets/_index.md>):

```sql
CREATE CONNECTION openai_connection TYPE HTTP
OPTIONS (
  host 'https://api.openai.com',
  base_path '/v1',
  bearer_token secret ('<secret-scope>', '<secret-key>')
);
```

Then install the `databricks-openai` package and use the proxy URL and workspace client in your agent code:

```bash
pip install --upgrade databricks-openai
```

```python
from databricks_openai import DatabricksOpenAI
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

client = DatabricksOpenAI(
    workspace_client=w,
    base_url=f"{w.config.host}/api/2.0/unity-catalog/connections/openai_connection/proxy/",
)

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

## Slack

Configure the Slack SDK to route through the Unity Catalog connections proxy. Create a Unity Catalog HTTP connection with host `https://slack.com` and base path `/api`, then use the proxy URL as the SDK base URL. Name the connection `slack_connection` and configure the provider credentials for your Slack app.

Install the libraries:

```bash
pip install --upgrade slack-sdk databricks-sdk
```

Replace `<channel-id>` with a channel where your Slack app can post. Running this example sends a message:

```python
from slack_sdk import WebClient
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

client = WebClient(
    token=w.config.authenticate()["Authorization"].split(" ")[1],
    base_url=f"{w.config.host}/api/2.0/unity-catalog/connections/slack_connection/proxy/",
)

result = client.chat_postMessage(channel="<channel-id>", text="Hello from Databricks!")
print(result["message"]["text"])
```

## Generic HTTP

For services without a dedicated SDK, use the `requests` library with the proxy URL directly. Replace the connection name, resource path, and JSON body with values for your API.

```bash
pip install --upgrade requests databricks-sdk
```

```python
import requests
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

response = requests.post(
    f"{w.config.host}/api/2.0/unity-catalog/connections/my_connection/proxy/api/v1/resource",
    headers={
        **w.config.authenticate(),
        "Content-Type": "application/json",
    },
    json={"key": "value"},
    timeout=30,
)
response.raise_for_status()
print(response.text)
```

For details on the proxy endpoint, supported authentication methods, and connection setup, see [Forward requests through the HTTP connection proxy](<../06_Data_guides/http/_index.md>).

## Wrap `http_request()` in a Unity Catalog function (legacy)

Note

Azure Databricks recommends the connections proxy shown above or [MCPs](<../12_Unity_Gateway/register_mcp_service.md>) for connecting agents to external services. Unity Catalog function tools that wrap `http_request` remain supported but are no longer the recommended approach.

You can also create a Unity Catalog function that wraps `http_request()` to call external services, which is useful for SQL-based tool definitions. The function uses the same Unity Catalog HTTP connection as the proxy approach, referenced by name in the `conn` parameter.

The following example uses the `slack_connection` above, whose base path is `/api`. Replace `<channel-id>` with your Slack channel ID. The function posts a message when invoked:

```sql
CREATE OR REPLACE FUNCTION main.default.slack_post_message(
  text STRING COMMENT 'message content'
)
RETURNS STRING
COMMENT 'Sends a Slack message by passing in the message and returns the response received from the external service.'
RETURN (http_request(
  conn => 'slack_connection',
  method => 'POST',
  path => '/chat.postMessage',
  json => to_json(named_struct(
    'channel', '<channel-id>',
    'text', text
  ))
)).text;
```

See [CREATE FUNCTION (SQL, Python, Scala, and Java)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function).

Note

SQL access with `http_request` is blocked for the User-to-Machine Per User and Dynamic Client Registration connection types. Use the Python Azure Databricks SDK instead.
