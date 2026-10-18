---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_prompt_trigger/03_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP prompt trigger for Azure Functions (public preview) - Annotations

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [MCP prompt trigger for Azure Functions (public preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server prompts in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `@McpPromptTrigger` annotation to create a function that exposes a prompt endpoint in your remote MCP server.

The annotation supports the following configuration options:

| Parameter | Description |
|---------|----------------------|
| **name** | (Required) The binding parameter name and unique prompt identifier. |
| **description** | (Optional) A friendly description of the prompt endpoint for clients. |
| **title** | (Optional) A human-readable title for display purposes in MCP client interfaces. |
| **promptArguments** | (Optional) An inline JSON array of argument definitions as an alternative to `McpPromptArgument` annotations. |
| **metadata** | (Optional) A JSON-serialized string of metadata for the prompt. |
| **icons** | (Optional) A JSON-serialized string of icon definitions for display in client interfaces. |

Use the `@McpPromptArgument` annotation to define individual prompt arguments. Annotate each argument parameter in your function with this annotation.

The `@McpPromptArgument` annotation supports the following configuration options:

| Parameter | Description |
|---------|----------------------|
| **name** | (Required) The argument name used as both the binding parameter name and the MCP protocol argument identifier. |
| **description** | (Optional) A description of what the argument represents. |
| **isRequired** | (Optional) If set to `true`, the argument is required when invoking the prompt. Defaults to `false`. |

## Decorators

_Applies only to the Python v2 programming model._

The following MCP prompt trigger properties are supported on `mcp_prompt_trigger`:

| Property    | Description |
|-------------|-----------------------------|
| **arg_name** | The variable name (usually `context`) used in function code to access the prompt invocation context. |
| **prompt_name** | (Required) The name of the MCP server prompt exposed by the function endpoint. |
| **description** | A description of the MCP server prompt that the function endpoint exposes. |
| **title** | An optional title for display purposes in MCP client interfaces. |
| **prompt_arguments** | A list of `PromptArgument` objects that define arguments the prompt accepts from clients. |

## Configuration

Define the trigger's binding options in your code. The following table describes each option: 

| Option | Description |
|-----------------------|-------------|
| **type** | Set to `mcpPromptTrigger`. Use only with generic definitions. |
| **promptName** | (Required) The name of the MCP server prompt that the function endpoint exposes. |
| **description** | A description of the MCP server prompt that the function endpoint exposes. |
| **promptArguments** | An object that defines prompt arguments using `promptArg` helpers. Each key is the argument name, and the value describes and configures the argument. |
| **handler** | The method that contains the actual function code. | 

For complete examples, see the [Example section](#example).
