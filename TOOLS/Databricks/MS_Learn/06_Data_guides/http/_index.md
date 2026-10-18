---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An HTTP connection is a Unity Catalog securable object that stores endpoint and credential information for an external HTTP service. Use an HTTP connection to send authenticated requests to external REST APIs from Azure Databricks without embedding credentials in your code. To connect agents to external Model Context Protocol (MCP) servers, use [MCP Services](<../../12_Unity_Gateway/register_mcp_service.md>), which integrate with Unity Catalog HTTP connections. Schema-level HTTP connections are generally available; metastore-level connections are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

## Sections (read in order)

1. [Region availability + Requirements](<01_Region_availability_Requirements.md>)
2. [Authentication methods for external services](<02_Authentication_methods_for_externa.md>)
3. [Create a connection to the external service](<03_Create_a_connection_to_the_externa.md>)
4. [Forward requests through the HTTP connection proxy](<04_Forward_requests_through_the_HTTP.md>)
5. [Send an HTTP request using `http_request`](<05_Send_an_HTTP_request_using_http_re.md>)
6. [Secure your network connectivity to external services](<06_Secure_your_network_connectivity_t.md>)
