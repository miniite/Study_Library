---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http/04_Forward_requests_through_the_HTTP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services - Forward requests through the HTTP connection proxy

[← Create a connection to the external service](<03_Create_a_connection_to_the_externa.md>) · [Send an HTTP request using `http_request` →](<05_Send_an_HTTP_request_using_http_re.md>) · section 4/6 of [Connect to external HTTP services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To send a request to an external REST API, Databricks recommends using the HTTP connection proxy. To connect an MCP client to an external MCP server, register an [MCP Service](<../../12_Unity_Gateway/register_mcp_service.md>) and use the service's endpoint.

The Unity Catalog HTTP connection proxy is a Databricks-hosted HTTP endpoint that forwards requests to external services on your behalf. Instead of managing authentication tokens in your application, you authenticate with Databricks and let Databricks inject the external service credentials from the Unity Catalog connection automatically.

This is most useful when:

- You need to call an external REST API from an application running outside Azure Databricks without storing credentials directly in your app.
- You want Databricks to handle credential storage, OAuth token refresh, and per-user authentication flows for external services.

**Permissions required:** `USE CONNECTION` on the connection object.

### Proxy endpoint URL

The proxy endpoint URL follows this format:

```
https://<workspace-hostname>/api/2.0/unity-catalog/connections/<connection-name>/proxy[/<sub-path>]
```

| Parameter | Description |
| --- | --- |
| `<connection-name>` | The name of the Unity Catalog HTTP connection. |
| `<sub-path>` | Optional. A path segment appended after the connection's `base_path` when constructing the outgoing URL. Omit to call the connection's base URL directly. |

### How the proxy constructs the outgoing request

The proxy combines the connection's host and `base_path` with the request sub-path to build the URL sent to the external service:

```
{connection host}{base_path}{sub-path}
```

For example, if your connection is configured with host `https://api.example.com` and base path `/v1`, a request to:

```
POST /api/2.0/unity-catalog/connections/my_connection/proxy/messages
```

Is forwarded to:

```
POST https://api.example.com/v1/messages
```

### Header forwarding

The proxy forwards your request headers to the external service with the following rules:

- **Blocked headers**: Internal Azure Databricks headers (such as `Authorization`, `Cookie`, `X-Databricks-*`, and similar session headers) are stripped before forwarding to prevent leaking Azure Databricks credentials to external services.
- **All other headers** you provide are forwarded unchanged to the external service. Use this to pass service-specific headers such as `Content-Type` or custom API keys required by the external service.

### Request body

The request body is forwarded as-is to the external service without modification.

### Supported HTTP methods

`GET`, `POST`, `PUT`, `PATCH`, `DELETE`

### Authentication

You authenticate with the proxy endpoint using standard Azure Databricks authentication (personal access token or OAuth). Azure Databricks then retrieves the external service credentials stored in the Unity Catalog connection and injects them into the outgoing request. All connection auth types (Bearer token, OAuth M2M, OAuth U2M Shared, OAuth U2M Per User) are supported. See [Authentication methods for external services](#authentication-methods-for-external-services).

### Example

The following example sends a POST request through the proxy to a Slack API endpoint. The Slack bearer token is stored in the `slack_connection` Unity Catalog connection and is never included in the client request.

```bash
curl -X POST \
  "https://<workspace-hostname>/api/2.0/unity-catalog/connections/slack_connection/proxy/chat.postMessage" \
  -H "Authorization: Bearer <databricks-token>" \
  -H "Content-Type: application/json" \
  -d '{"channel": "C123456", "text": "Hello from Databricks!"}'
```

If `slack_connection` is configured with host `https://slack.com` and base path `/api`, this request is forwarded to `https://slack.com/api/chat.postMessage` with the Slack credentials automatically injected by Azure Databricks.
