---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_prompt_trigger/04_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP prompt trigger for Azure Functions (public preview) - Usage

[← Annotations](<03_Annotations.md>) · [overview ↑](<_index.md>) · section 4/4 of [MCP prompt trigger for Azure Functions (public preview)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server prompts in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-prompt-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MCP prompt trigger can bind to the following types:

| Type | Description |
| --- | --- |
| [PromptInvocationContext] | An object representing the prompt invocation, including the prompt name, arguments, session ID, and transport information. |

[PromptInvocationContext]: https://github.com/Azure/azure-functions-mcp-extension/blob/main/src/Microsoft.Azure.Functions.Worker.Extensions.Mcp/Abstractions/PromptInvocationContext.cs

The `PromptInvocationContext` type provides the following properties:

| Property | Type | Description |
| --- | --- | --- |
| **Name** | `string` | The name of the prompt being invoked. |
| **Arguments** | `Dictionary<string, string>?` | The arguments provided for the prompt invocation. |
| **SessionId** | `string?` | The session ID associated with the current prompt invocation. |
| **Transport** | `Transport?` | Transport information for the current invocation. |

The `@McpPromptTrigger` annotation binds to a `String` parameter that contains the prompt invocation context as a JSON string. The trigger function receives argument values through parameters annotated with `@McpPromptArgument`.

The prompt handler function has two parameters: 

| Parameter | Type | Description |
| --- | --- | --- |
| **ctx** | `PromptInvocationContext` | The prompt invocation context, which includes the prompt `name`, `arguments`, `sessionId`, and `transport` information. |
| **context** | `InvocationContext` | The Azure Functions invocation context, which provides logging and other runtime information. |

### Prompt arguments

MCP clients invoke prompts with arguments to provide data and context for generating the prompt message. Clients know how to collect and pass these arguments based on the argument definitions that the prompt advertises as part of the protocol. You define arguments for the prompt in your function code.

When you define a prompt argument, make it optional by default. The client can omit it when invoking the prompt. Explicitly mark arguments as required if the prompt can't operate without them.

In C#, you can define arguments for your prompts in several ways. Which approach you use is a matter of code style preference. The options are:

- Your function takes input parameters by using the `McpPromptArgument` attribute.
- You use the `FunctionsApplicationBuilder` to define arguments in your `Program.cs` file.

**`McpPromptArgument` attribute**

Define one or more prompt arguments by applying the `McpPromptArgument` attribute to input binding-style parameters in your function.  

The `McpPromptArgumentAttribute` type supports these properties:

| Property | Description |
| ---- | ----- |
| **ArgumentName** | Name of the prompt argument that gets exposed to clients. |
| **Description** | Description of what the argument represents. |
| **IsRequired** | (Optional) If set to `true`, the prompt argument is required when invoking the prompt. Defaults to `false`. |

You can see these attributes used in the `CodeReviewPrompt` in the [Examples](#example).

**`FunctionsApplicationBuilder`**

Define one or more prompt arguments in your entry point (`Program.cs`) file by using an `McpPromptBuilder` returned by the `ConfigureMcpPrompt()` method on `FunctionsApplicationBuilder`. This example calls the `WithArgument` method on the builder for the `code_review` prompt to set the arguments:

```csharp
var builder = FunctionsApplication.CreateBuilder(args);

builder.ConfigureFunctionsWebApplication();

builder
    .ConfigureMcpPrompt("code_review")
    .WithArgument("code", "The code to review", required: true)
    .WithArgument("language", "The programming language");

// other configuration

builder.Build().Run();
```

You can call the `WithArgument()` method multiple times to define multiple arguments for the prompt.

---

You can configure prompt arguments in the trigger definition's `prompt_arguments` field, which is a list of `PromptArgument` objects.

A `PromptArgument` is constructed as:

```python
func.PromptArgument("argument_name", "Description of the argument", required=True)
```

The fields of a `PromptArgument` are:

| Property | Description |
| ---- | ----- |
| **name** | Name of the prompt argument that you expose to clients. |
| **description** | Description of what the argument represents. |
| **required** | (Optional) If set to `True`, the argument is required when invoking the prompt. Defaults to `False`. |

In Java, define prompt arguments by using the `@McpPromptArgument` annotation on individual function parameters. Annotate each parameter that represents a prompt argument with this annotation. Specify the argument name, description, and whether it's required.

You can see these annotations used in the [Examples](#example).

```typescript
  promptArguments: {
    code: promptArg.describe("The code to review").isRequired(),
    language: promptArg.describe("The programming language"),
  }
```

### Return types

The MCP prompt trigger supports the following return types:

| Type | Description |
| --- | --- |
| `string` | Returned as a single user-role text message in the MCP `GetPromptResult`. |

The MCP prompt trigger supports the following return types:

| Type | Description |
| --- | --- |
| `String` | Returned as a single user-role text message in the MCP `GetPromptResult`. |

The MCP prompt trigger supports the following return types:

| Type | Description |
| --- | --- |
| `str` | Returned as a single user-role text message in the MCP `GetPromptResult`. |

The function should return a `string` containing the prompt message text. The string is wrapped as a single user-role text message in the MCP `GetPromptResult`.

### Prompt discovery

When a function app starts, it registers all prompt trigger functions with the MCP server. Clients discover available prompts by calling the MCP `prompts/list` method. This method returns each prompt's name, title, description, arguments, icons, and metadata (through the `meta` field). Clients invoke a prompt by calling `prompts/get` with the prompt name and arguments.

### Sessions

The `SessionId` property on `PromptInvocationContext` identifies the MCP session making the request. Use this property to maintain per-session state or apply session-specific logic when generating prompts.

## host.json settings

The host.json file contains settings that control MCP trigger behaviors. See the [host.json settings](<../functions_bindings_mcp/04_host_json_settings.md#hostjson-settings>) section for details regarding available settings.

## Related articles

[MCP tool trigger for Azure Functions](<../functions_bindings_mcp_tool_trigger/_index.md>)  
[MCP resource trigger for Azure Functions](<../functions_bindings_mcp_resource_trigger/_index.md>)
