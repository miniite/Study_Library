---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp/11_Referencing_custom_assemblies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference - Referencing custom assemblies

[← Referencing external assemblies](<10_Referencing_external_assemblies.md>) · [Retry policies →](<12_Retry_policies.md>) · section 11/48 of [Azure Functions legacy C# script (.csx) developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/48)** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To reference a custom assembly, you can use either a *shared* assembly or a *private* assembly:

* Shared assemblies are shared across all functions within a function app. To reference a custom assembly, upload the assembly to a folder named `bin` in the root folder (wwwroot) of your function app.

* Private assemblies are part of a given function's context, and support side-loading of different versions. Private assemblies should be uploaded in a `bin` folder in the function directory. Reference the assemblies using the file name, such as `#r "MyAssembly.dll"`.

For information on how to upload files to your function folder, see the section on [package management](#using-nuget-packages).

### Watched directories

The directory that contains the function script file is automatically watched for changes to assemblies. To watch for assembly changes in other directories, add them to the `watchDirectories` list in [host.json](<../../11_Reference/functions_host_json/_index.md>).

## Using NuGet packages

By default, the [supported set of Functions extension NuGet packages](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>) are made available to your C# script function app by using extension bundles. To learn more, see [Extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).

If you need to add custom NuGet packages not included in an extension bundle, you should instead develop your C# functions locally as a [compiled C# class library project that uses the isolated process model](<../dotnet_isolated_process_guide/_index.md>).

## Environment variables

To get an environment variable or an app setting value, use `System.Environment.GetEnvironmentVariable`, as shown in the following code example:

```csharp
public static void Run(TimerInfo myTimer, ILogger log)
{
    log.LogInformation($"C# Timer trigger function executed at: {DateTime.Now}");
    log.LogInformation(GetEnvironmentVariable("AzureWebJobsStorage"));
    log.LogInformation(GetEnvironmentVariable("WEBSITE_SITE_NAME"));
}

public static string GetEnvironmentVariable(string name)
{
    return name + ": " +
        System.Environment.GetEnvironmentVariable(name, EnvironmentVariableTarget.Process);
}
```
