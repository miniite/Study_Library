---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/01_Prerequisites_API_operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Prerequisites + API operations

[← overview](<_index.md>) · [Create a connection →](<02_Create_a_connection.md>) · section 1/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Have your MCP server URL and authentication details ready, or use an existing HTTP connection.
- Check the [registration permissions](<../register_mcp_service.md#requirements>) or [update and delete permissions](<../govern_mcp_service/_index.md>) for your operation.
- Install and authenticate the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) or your chosen SDK. SDK snippets assume an authenticated workspace client.

Replace `main.default.my_mcp`, the connection name, and `data-team` with your own values. Creating MCPs with SQL commands such as `CREATE MCP SERVICE` isn't supported.

The [MCP REST API](https://docs.databricks.com/api/ai-gateway/v1/mcp-service) provides these operations. Follow each link for its fields, permissions, and responses.

| Operation | Use it to |
| --- | --- |
| [Create](https://docs.databricks.com/api/ai-gateway/v1/create-mcp-service) | Register an MCP server through an HTTP connection. |
| [List](https://docs.databricks.com/api/ai-gateway/v1/list-mcp-services) | Find MCPs you can access in a schema. |
| [Get](https://docs.databricks.com/api/ai-gateway/v1/get-mcp-service) | Read an MCP's configuration and current `etag`. |
| [Update](https://docs.databricks.com/api/ai-gateway/v1/update-mcp-service) | Change the comment, connection, tool selection, or rate limits. |
| [Delete](https://docs.databricks.com/api/ai-gateway/v1/delete-mcp-service) | Remove a registered MCP. |
| [Sign in](https://docs.databricks.com/api/ai-gateway/v1/create-mcp-service-user-mapped-credential) | Sign in or re-authenticate the caller with the provider. |
| [Check sign-in](https://docs.databricks.com/api/ai-gateway/v1/get-mcp-service-user-mapped-credential) | Read the caller's provider login state. |
| [Sign out](https://docs.databricks.com/api/ai-gateway/v1/delete-mcp-service-user-mapped-credential) | Revoke the caller's provider credential. |

To discover and call tools, use an [MCP client](<../../13_Develop_agents/use_mcp_tools/_index.md>) with the MCP URL, `https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>`. These management APIs use the `unity-catalog` OAuth scope. MCP tool calls use `ai-gateway`.
