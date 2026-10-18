---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_prompt_trigger/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP prompt trigger for Azure Functions (public preview) - Attributes

[← Example](<01_Example.md>) · [Annotations →](<03_Annotations.md>) · section 2/4 of [MCP prompt trigger for Azure Functions (public preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server prompts in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

C# libraries use `McpPromptTriggerAttribute` to define the function trigger. 

The attribute's constructor takes the following parameters:

| Parameter | Description |
|---------|----------------------|
| **PromptName** | (Required) The name of the prompt that the MCP trigger endpoint exposes. |

The attribute also supports the following named properties:

| Property | Description |
|---------|----------------------|
| **Title** | (Optional) A human-readable title for display purposes in MCP client interfaces. |
| **Description** | (Optional) A friendly description of the prompt endpoint for clients. |
| **PromptArguments** | (Optional) A JSON-serialized string representation of the prompt arguments schema. You can also use the `McpPromptArgument` attribute as an alternative way to provide arguments. |
| **Metadata** | (Optional) A JSON-serialized string of metadata for the prompt. |
| **Icons** | (Optional) A JSON-serialized string of icon definitions for display in client interfaces. |

See [Usage](#usage) to learn how to define arguments of the prompt as input parameters.
