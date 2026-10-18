---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http/05_Send_an_HTTP_request_using_http_re"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services - Send an HTTP request using `http_request`

[← Forward requests through the HTTP connection proxy](<04_Forward_requests_through_the_HTTP.md>) · [Secure your network connectivity to external services →](<06_Secure_your_network_connectivity_t.md>) · section 5/6 of [Connect to external HTTP services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

`http_request` is deprecated. Use the [Unity Catalog connections proxy endpoint](#proxy) with the provider's SDK for new code.

Send HTTP requests to the service using the `http_request` built-in SQL function.

**Permissions required:** `USE CONNECTION` on the connection object.

Run the following SQL command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `connection-name`: The [connection object](#connection) that specifies the host, port, base\_path, and access credentials.
- `http-method`: The HTTP request method used to make the call. For example: `GET`, `POST`, `PUT`, `DELETE`
- `path`: The path to concatenate after the `base_path` to invoke the service resource.
- `json`: The JSON body to send with the request.
- `headers`: A map to specify the request headers.

```sql
SELECT http_request(
  conn => <connection-name>,
  method => <http-method>,
  path => <path>,
  json => to_json(named_struct(
    'text', text
  )),
  headers => map(
    'Accept', "application/vnd.github+json"
  )
);
```

Note

SQL access with `http_request` is blocked for the User-to-Machine Per User and Dynamic Client Registration connection types. Use the Python Databricks SDK instead.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import ExternalFunctionRequestHttpMethod

WorkspaceClient().serving_endpoints.http_request(
  conn="connection-name",
  method=ExternalFunctionRequestHttpMethod.POST,
  path="/api/v1/resource",
  json={"key": "value"},
  headers={"extra-header-key": "extra-header-value"},
)
```

## Use HTTP connections for agent tools

HTTP connections are the foundation for connecting agents to external tools like Slack, Google Calendar, or any service with an API. To connect an agent to an external MCP server, register an [MCP Service](<../../12_Unity_Gateway/register_mcp_service.md>), which uses a schema-level HTTP connection to manage authentication. To call REST APIs directly from agent code, use the [connections proxy](#proxy).
