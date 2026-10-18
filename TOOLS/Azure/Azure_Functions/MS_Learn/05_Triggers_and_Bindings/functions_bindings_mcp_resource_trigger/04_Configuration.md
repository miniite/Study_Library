---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_resource_trigger/04_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP resource trigger for Azure Functions - Configuration

[← Decorators](<03_Decorators.md>) · [Attributes →](<05_Attributes.md>) · section 4/7 of [MCP resource trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server resources in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Define the trigger's binding options in your code. The trigger supports the following options: 

| Option | Description |
|-----------------------|-------------|
| **type** | Set to `mcpResourceTrigger`. Use only with generic definitions. |
| **uri** | (Required) The URI of the MCP resource that the function endpoint exposes. Must be an absolute URI. |
| **resourceName** | (Required) The human-readable name of the MCP resource that the function endpoint exposes. |
| **title** | An optional title for display purposes in MCP client interfaces. |
| **description**  | A description of the MCP resource that the function endpoint exposes.  |
| **mimeType** | The MIME type of the content returned by the resource. For example, `text/html;profile=mcp-app`. |
| **size** | The expected size of the resource content in bytes, if known. |
| **metadata** | A JSON-serialized string of extra metadata for the resource. |
| **handler** | The method that contains the actual function code. |
