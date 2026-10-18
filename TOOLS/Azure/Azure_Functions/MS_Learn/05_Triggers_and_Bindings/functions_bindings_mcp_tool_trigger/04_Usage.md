---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp_tool_trigger/04_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-tool-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP tool trigger for Azure Functions - Usage

[← Annotations](<03_Annotations.md>) · [overview ↑](<_index.md>) · section 4/4 of [MCP tool trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how you can use a trigger endpoint to expose functions as model context protocol (MCP) server tools in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-tool-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp-tool-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MCP tool trigger can bind to the following types:

| Type | Description |
| --- | --- |
| [ToolInvocationContext] | An object representing the tool call, including the tool name and arguments for the call. |
| JSON serializable types | Functions attempts to deserialize the tool arguments into a plain-old CLR object (POCO) type. This type is also used to [define tool properties](#tool-properties).<br/><br/>When binding to a JSON serializable type, you can optionally also include a parameter of type [ToolInvocationContext] to access the tool call information. |

[ToolInvocationContext]: https://github.com/Azure/azure-functions-mcp-extension/blob/main/src/Microsoft.Azure.Functions.Worker.Extensions.Mcp/Abstractions/ToolInvocationContext.cs

### Tool properties

MCP clients invoke tools with arguments to provide data and context for the tool's operation. The clients know how to collect and pass these arguments based on properties that the tool advertises as part of the protocol. You therefore need to define properties of the tool in your function code.

When you define a tool property, make it optional by default. The client can omit it when invoking the tool. Explicitly mark properties as required if the tool can't operate without them.

> **Note**
> Earlier versions of the MCP extension preview made all tool properties required by default. This behavior changed as of version `1.0.0-preview.7`. Now, you must explicitly mark properties as required.

In C#, you can define properties for your tools in several ways. Which approach you use is a matter of code style preference. The options are:

- Your function takes input parameters by using the `McpToolProperty` attribute.
- You define a custom type with the properties, and the function binds to that type.
- You use the `FunctionsApplicationBuilder` to define properties in your `Program.cs` file.

**`McpToolProperty` attribute**

Define one or more tool properties by applying the `McpToolProperty` attribute to input binding-style parameters in your function.  

The `McpToolPropertyAttribute` type supports these properties:

| Property | Description |
| ---- | ----- |
| **PropertyName** | Name of the tool property that gets exposed to clients.  |
| **Description** | Description of what the tool property does.  |
| **IsRequired** | (Optional) If set to `true`, the tool property is required as an argument for tool calls. Defaults to `false`. |

The property type is inferred from the type of the parameter to which you apply the attribute. For example, `[McpToolProperty("snippetname", "The name of the snippet.", true)] string name` defines a required tool property named `snippetname` of type `string` in MCP messages.

You can see these attributes used in the `SaveSnippet` tool in the [Examples](#example).

**Bind to custom type**

Define one or more tool properties by binding to a plain-old CLR object (POCO) type that you define. Properties of that type automatically expose as tool properties. Use the [Description] attribute to provide a description for each property. Indicate that a property is required by using the `required` keyword. The class property type informs the type used in MCP messages.

This example uses a custom type to define tool properties for the `SaveSnippet` tool:

```csharp
public class SaveSnippetRequest
{
    [Description("The name of the snippet.")]
    public required string SnippetName { get; set; }

    [Description("The code snippet.")]
    public required string Snippet { get; set; }            
}

private const string BlobPath = "snippets/{mcptoolargs.snippetname}.json";

[Function(nameof(SaveSnippet))]
[BlobOutput(BlobPath)]
public string SaveSnippet(
    [McpToolTrigger("save_snippet", "Saves a code snippet into your snippet collection.")] SaveSnippetRequest request,
        ToolInvocationContext context
)
{
    return request.Snippet;
}
```

**`FunctionsApplicationBuilder`**

Define one or more tool properties in your entry point (`Program.cs`) file by using an `McpToolBuilder` returned by the `ConfigureMcpTool()` method on `FunctionsApplicationBuilder`. This example calls the `WithProperty` method on the builder for the `GetSnippet` tool to set the properties of the tool:

```csharp
var builder = FunctionsApplication.CreateBuilder(args);

builder.ConfigureFunctionsWebApplication();

builder
    .ConfigureMcpTool("get_snippets")
    .WithProperty("snippetname", "string", "The name of the snippet.", required: true);

// other configuration

builder.Build().Run();
```

You can call the `WithProperty()` method multiple times to define multiple properties for the tool. Each call to `WithProperty()` includes a string representation of the MCP property type, which might not directly correspond to a CLR type. For example, use `"boolean"` to define a boolean property, even though the corresponding CLR type is `bool`. Valid types are: `"string"`, `"number"`, `"integer"`, `"boolean"`, `"object"`.

---

In Java, define tool properties by using the `@McpToolProperty` annotation on individual function parameters. Annotate each parameter that represents a tool property with this annotation. Specify the property name, type, description, and whether it's required.

You can see these annotations used in the [Examples](#example).
You can configure tool properties in the trigger definition's `toolProperties` field, which is a string representation of an array of `ToolProperty` objects. 

A `ToolProperty` object has this structure:

```json
{
    "propertyName": "Name of the property",
    "propertyType": "Type of the property",
    "description": "Optional property description",
    "isRequired": true|false,
    "isArray": true|false
}
``` 

The fields of a `ToolProperty` object are:

| Property | Description |
| ---- | ----- |
| **propertyName** | Name of the tool property that you expose to clients. |
| **propertyType** | Type of the tool property. Valid types are: `string`, `number`, `integer`, `boolean`, `object`. See `isArray` for array types. |
| **description** | Description of what the tool property does. |
| **isRequired** | (Optional) If set to `true`, the tool property is required as an argument for tool calls. Defaults to `false`. |
| **isArray** | (Optional) If set to `true`, the tool property is an array of the specified property type. Defaults to `false`. |

You can provide the `toolProperties` field as an array of `ToolProperty` objects, or you can use the `arg` helpers from `@azure/functions` to define properties in a more type-safe way:

```typescript
  toolProperties: {
    [SNIPPET_NAME_PROPERTY_NAME]: arg.string().describe(SNIPPET_NAME_PROPERTY_DESCRIPTION)
  }
```

For more information, see [Examples](#example).

## host.json settings

The host.json file contains settings that control MCP trigger behaviors. See the [host.json settings](<../functions_bindings_mcp/04_host_json_settings.md#hostjson-settings>) section for details about available settings.
