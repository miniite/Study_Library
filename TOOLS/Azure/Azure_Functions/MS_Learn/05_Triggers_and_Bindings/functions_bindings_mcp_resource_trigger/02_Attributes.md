---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_resource_trigger/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP resource trigger for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Decorators →](<03_Decorators.md>) · section 2/7 of [MCP resource trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server resources in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-resource-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

C# libraries use `McpResourceTriggerAttribute` to define the function trigger. 

The attribute's constructor takes the following parameters:

| Parameter | Description |
|---------|----------------------|
| **Uri** | (Required) The URI of the resource, which defines the resource's address. For example, `ui://weather/index.html` defines a static resource URI. |
| **ResourceName** | (Required) The name of the resource that the MCP resource trigger endpoint exposes. |

The attribute also supports the following named properties:

| Property | Description |
|---------|----------------------|
| **Description** | (Optional) A friendly description of the resource endpoint for clients. |
| **Title** | (Optional) A human-readable title for display purposes in MCP client interfaces. |
| **MimeType** | (Optional) The MIME type of the content returned by the resource. For example, `text/html;profile=mcp-app` for MCP App UI resources, `text/plain` for plain text, or `application/json` for JSON data. |
| **Size** | (Optional) The size of the resource content in bytes. |
| **Metadata** | (Optional) A JSON-serialized string of metadata for the resource. You can also use the `McpMetadata` attribute as an alternative way to provide metadata. |

You can use the `[McpMetadata]` attribute to provide more metadata for resources. This metadata is included in the meta field of each resource when clients call `resources/list`, and can influence how the resource content is displayed or processed.

See [Usage](#usage) to learn how the resource trigger provides data to your function.
