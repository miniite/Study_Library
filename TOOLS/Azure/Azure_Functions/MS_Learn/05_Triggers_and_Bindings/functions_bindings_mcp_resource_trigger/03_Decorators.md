---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_resource_trigger/03_Decorators"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP resource trigger for Azure Functions - Decorators

[← Attributes](<02_Attributes.md>) · [Configuration →](<04_Configuration.md>) · section 3/7 of [MCP resource trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server resources in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following MCP resource trigger properties are supported on `mcp_resource_trigger`:

| Property    | Description |
|-------------|-----------------------------|  
| **arg_name** | The variable name (usually `context`) used in function code to access the trigger payload. |
| **uri**  | (Required) Unique URI identifier for the resource. Must be an absolute URI. |
| **resource_name**  | (Required) Human-readable name of the resource. |
| **title** | An optional title for display purposes in MCP client interfaces. |
| **description**  | A description of the MCP resource exposed by the function endpoint. |
| **mime_type** | The MIME type of the content returned by the resource. For example, `text/html;profile=mcp-app` for MCP App UI resources, `text/plain` for plain text. |
| **size** | The expected size of the resource content in bytes, if known. |
| **metadata** | A JSON-serialized string of extra metadata for the resource. |

> **Note**
> Decorators are only available in the Python v2 programming model.
