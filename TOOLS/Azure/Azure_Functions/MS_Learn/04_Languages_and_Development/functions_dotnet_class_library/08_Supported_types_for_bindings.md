---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_dotnet_class_library/08_Supported_types_for_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop legacy C# class library functions using Azure Functions - Supported types for bindings

[← ReadyToRun](<07_ReadyToRun.md>) · [Writing multiple output values →](<09_Writing_multiple_output_values.md>) · section 8/15 of [Develop legacy C# class library functions using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/15)** - Understand how to use C# to develop and publish code as class libraries that run in-process with the Azure Functions runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each binding has its own supported types; for instance, a blob trigger attribute can be applied to a string parameter, a POCO parameter, a `CloudBlockBlob` parameter, or any of several other supported types. The [binding reference article for blob bindings](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/08_Usage.md#usage>) lists all supported parameter types. For more information, see [Triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) and the [binding reference docs for each binding type](<../../05_Triggers_and_Bindings/functions_triggers_bindings/06_Custom_bindings.md#related-content>).

> **Tip**
>
> If you plan to use the HTTP or WebHook bindings, plan to avoid port exhaustion that can be caused by improper instantiation of `HttpClient`. For more information, see [How to manage connections in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections).

## Binding to method return value

You can use a method return value for an output binding, by applying the attribute to the method return value. For examples, see [Triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).

Use the return value only if a successful function execution always results in a return value to pass to the output binding. Otherwise, use `ICollector` or `IAsyncCollector`, as shown in the following section.
