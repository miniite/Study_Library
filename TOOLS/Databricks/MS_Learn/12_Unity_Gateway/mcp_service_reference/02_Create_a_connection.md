---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/02_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Create a connection

[← Prerequisites + API operations](<01_Prerequisites_API_operations.md>) · [Create an MCP →](<03_Create_an_MCP.md>) · section 2/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a schema-level HTTP connection to your MCP server. These examples connect to `https://mcp.example.com/mcp` with a bearer token. For OAuth and other authentication settings, see [HTTP connection settings](<../../06_Data_guides/http/_index.md>).

For REST or CLI, save this request as `connection.json`, replacing the URL and token with your server's values. Keep this credential file out of source control.

```json
{
  "name": "my_connection",
  "parent": "schemas/main.default",
  "connection_type": "HTTP",
  "options": {
    "host": "https://mcp.example.com",
    "port": "443",
    "base_path": "/mcp",
    "bearer_token": "<mcp-server-token>"
  }
}
```

### REST API

Send the request to the [Connections API](https://docs.databricks.com/api/workspace/connections/create):

```bash
databricks api post /api/2.1/unity-catalog/connections --json @connection.json
```

### CLI

```bash
databricks connections create --json @connection.json
```

### Python SDK

Make the server's bearer token available in the `MCP_SERVER_TOKEN` environment variable.

```python
import os
from databricks.sdk import WorkspaceClient
from databricks.sdk.service import catalog as c

w = WorkspaceClient()

connection = w.connections.create(
    name="my_connection",
    parent="schemas/main.default",
    connection_type=c.ConnectionType.HTTP,
    options={
        "host": "https://mcp.example.com",
        "port": "443",
        "base_path": "/mcp",
        "bearer_token": os.environ["MCP_SERVER_TOKEN"],
    },
)
```

The connection's full name is `main.default.my_connection`. Reference it as `connections/main.default.my_connection` when creating the MCP below. If the connection already exists, use its name and skip this step.
