---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_resource_trigger/07_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP resource trigger for Azure Functions - Usage

[← Metadata annotation](<06_Metadata_annotation.md>) · [overview ↑](<_index.md>) · section 7/7 of [MCP resource trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server resources in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MCP resource trigger can bind to the following types:

| Type | Description |
| --- | --- |
| [ResourceInvocationContext] | An object representing the resource request, including the resource URI, session ID, and transport information. |

[ResourceInvocationContext]: https://github.com/Azure/azure-functions-mcp-extension/blob/main/src/Microsoft.Azure.Functions.Worker.Extensions.Mcp/Abstractions/ResourceInvocationContext.cs

The `ResourceInvocationContext` type provides the following properties:

| Property | Type | Description |
| --- | --- | --- |
| **Uri** | `string` | The URI of the resource being requested. |
| **SessionId** | `string?` | The session ID associated with the current resource invocation. |
| **Transport** | `Transport?` | Transport information for the current invocation. |

The `mcp_resource_trigger` decorator binds to a context parameter that represents the resource request from the MCP client. The trigger can bind to the following types: `str`, `dict`, or `bytes`.

The resource handler function has two parameters: 

| Parameter | Type | Description |
| --- | --- | --- |
| **messages** | `T` (defaults to `unknown`) | The trigger payload passed by the MCP extension. (The preceding example names this parameter `resourceContext`.) |
| **context** | `InvocationContext` | The Azure Functions invocation context, which provides logging and other runtime information. |

The MCP resource trigger binds the resource invocation context to a function parameter. The trigger can bind to the following types: `String`, or `byte[]` for binary content.

### Resource URIs

MCP resources use URIs to define the address of the resource. The URI uniquely identifies the resource and is what clients use to request it. You can use any URI scheme appropriate for your resource, such as `ui://` for UI resources or `file://` for file-based resources.

### Resource metadata

Use the `McpMetadata` attribute to provide extra metadata for resources. MCP clients receive this metadata, and it can affect how the resource content is displayed or processed.

To provide extra metadata for resources, use the `metadata` parameter on the `mcp_resource_trigger` decorator. This metadata is a JSON-serialized string included in the `meta` field of each resource when clients call `resources/list`. It can affect how the resource content is displayed or processed.

Use the `metadata` option to provide extra metadata for resources. This metadata is a JSON-serialized string included in the `meta` field of each resource when clients call `resources/list`. It can affect how the resource content is displayed or processed.

Use the `@McpMetadata` annotation to provide extra metadata for resources. This metadata is a JSON-serialized string included in the `meta` field of each resource when clients call `resources/list`. It can affect how the resource content is displayed or processed.

### Return types

The MCP resource trigger supports the following return types:

| Type | Description |
| --- | --- |
| `string` | Returned as text content in the MCP `ReadResourceResult`. |
| `byte[]` | Returned as base64-encoded blob content in the MCP `ReadResourceResult`. |

The MCP resource trigger supports the following return types:

| Type | Description |
| --- | --- |
| `str` | Returned as text content in the MCP `ReadResourceResult`. |
| `bytes` | Returned as binary content in the MCP `ReadResourceResult`. |

The function should return a `string` containing the resource content (for example, HTML, JSON, or plain text).

The MCP resource trigger supports the following return types:

| Type | Description |
| --- | --- |
| `String` | Returned as text content in the MCP `ReadResourceResult`. |
| `byte[]` | Returned as base64-encoded binary content in the MCP `ReadResourceResult`. Set `dataType = "binary"` on the annotation when returning binary content. |

### Resource discovery

When a function app starts, it registers all resource trigger functions with the MCP server. Clients discover available resources by calling the MCP `resources/list` method. This method returns each resource's URI, name, description, MIME type, size, and metadata (through the `meta` field). Clients read a resource by calling `resources/read` with the resource URI.

### Sessions

The `SessionId` property on `ResourceInvocationContext` identifies the MCP session making the request. Use this property to maintain per-session state or apply session-specific logic when serving resources.

For more information, see [Examples](#example).

## host.json settings

The host.json file contains settings that control MCP trigger behaviors. See the [host.json settings](<../functions_bindings_mcp/04_host_json_settings.md#hostjson-settings>) section for details regarding available settings.

## Related articles

[MCP tool trigger for Azure Functions](<../functions_bindings_mcp_tool_trigger/_index.md>)
