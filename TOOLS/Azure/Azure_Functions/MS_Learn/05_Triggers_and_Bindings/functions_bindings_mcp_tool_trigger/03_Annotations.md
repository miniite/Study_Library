---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_tool_trigger/03_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-tool-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP tool trigger for Azure Functions - Annotations

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [MCP tool trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server tools in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-tool-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-tool-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `@McpToolTrigger` annotation to create a function that exposes a tool endpoint in your remote MCP server. 

The annotation supports the following configuration options:

| Parameter | Description |
|---------|----------------------|
| **name**| (Required) name of the tool that the MCP trigger endpoint exposes. |
| **description**| (Optional) friendly description of the tool endpoint for clients. |

Use the `@McpToolProperty` annotation to define individual properties for your tools. Annotate each property parameter in your function with this annotation.

The `@McpToolProperty` annotation supports the following configuration options:

| Parameter | Description |
|---------|----------------------|
| **name**| (Required) name of the tool property that clients see. |
| **propertyType**| (Required) type of the tool property. Valid types are: `string`, `number`, `integer`, `boolean`, `object`. |
| **description**| (Optional) description of what the tool property does. |
| **isRequired** | (Optional) if set to `true`, the tool property is required as an argument for tool calls. Defaults to `false`. |
| **isArray** | (Optional) if set to `true`, the tool property is an array of the specified property type. Defaults to `false`. |

## Decorators

_Applies only to the Python v2 programming model._

The `mcp_tool_trigger` decorator requires version 1.24.0 or later of the [`azure-functions` package](https://pypi.org/project/azure-functions/). The following MCP trigger properties are supported on `mcp_tool_trigger`:

| Property    | Description |
|-------------|-----------------------------|
| **arg_name** | The variable name (usually `context`) used in function code to access the execution context. |
| **tool_name**  | (Required) The name of the MCP server tool exposed by the function endpoint. |
| **description**  | A description of the MCP server tool that the function endpoint exposes.  |
| **tool_properties** | The JSON string representation of one or more property objects that expose properties of the tool to clients.  |

## Configuration

Define the trigger's binding options in your code. The following table describes each option: 

| Option | Description |
|-----------------------|-------------|
| **type** | Set to `mcpToolTrigger`. Use only with generic definitions. |
| **toolName** | (Required) The name of the MCP server tool that the function endpoint exposes. |
| **description**  | A description of the MCP server tool that the function endpoint exposes.  |
| **toolProperties** | An array of `toolProperty` objects that expose properties of the tool to clients.  |
| **extraOutputs** | When defined, sends function output to another binding.  |
| **handler** | The method that contains the actual function code. | 

For complete examples, see the [Example section](#example).
