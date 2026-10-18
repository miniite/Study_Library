---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/04_Project_and_package_references"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Project and package references

[← Project structure](<03_Project_structure.md>) · [Start-up and configuration →](<05_Start_up_and_configuration.md>) · section 4/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A .NET project for Azure Functions that uses the isolated worker model uses a Functions-specific project SDK and a unique set of packages for core functionality and binding extensions.

### Core SDK and package

To build and run your .NET functions in an isolated worker process, you need:

- [Microsoft.Azure.Functions.Worker], which provides the worker runtime.
- A build SDK that generates function metadata and prepares the project for deployment.

For projects that target a supported version of .NET or .NET Framework, use `Azure.Functions.Sdk` as the project SDK. The following example shows the basic project configuration:

```xml
<Project Sdk="Azure.Functions.Sdk/1.0.0">
    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="2.52.0" />
        <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore" Version="2.1.0" />
    </ItemGroup>
</Project>
```

`Azure.Functions.Sdk` also supports standard [MSBuild project SDK resolution](https://learn.microsoft.com/en-us/visualstudio/msbuild/how-to-use-project-sdk#how-project-sdks-are-resolved). If your repository uses a _global.json_ file to manage MSBuild project SDK versions, you can omit the version from the project file:

```xml
<Project Sdk="Azure.Functions.Sdk" />
```

Then specify the version in _global.json_:

```json
{
    "msbuild-sdks": {
        "Azure.Functions.Sdk": "1.0.0"
    }
}
```

You must explicitly reference `Microsoft.Azure.Functions.Worker`. Keeping this reference explicit lets NuGet resolve the highest worker version required by your dependency graph. If the package is missing after restore, the SDK emits [AZFW0111](https://learn.microsoft.com/en-us/azure/azure-functions/errors-diagnostics/msbuild-sdk-rules/azfw0111).

`Azure.Functions.Sdk` automatically provides the underlying .NET SDK, sets `AzureFunctionsVersion` to `v4`, adds the source generators and analyzers used for function metadata, and integrates with Functions tooling so that [`dotnet run`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-run) starts the Functions host when [Azure Functions Core Tools](<../functions_run_local/_index.md>) is installed.

The minimum worker and build SDK versions depend on your target .NET version:

| .NET version | `Microsoft.Azure.Functions.Worker` | Build SDK |
| --- | --- | --- |
| .NET 10 | 2.50.0 or later | `Azure.Functions.Sdk` 1.0.0 or later |
| .NET 9 | 2.0.0 or later | `Azure.Functions.Sdk` 1.0.0 or later |
| .NET 8 | 1.16.0 or later | `Azure.Functions.Sdk` 1.0.0 or later |
| .NET Framework | 1.16.0 or later | `Azure.Functions.Sdk` 1.0.0 or later |

### Migrate to Azure.Functions.Sdk

For a project that targets a supported version of .NET or .NET Framework, migrate from the `Microsoft.Azure.Functions.Worker.Sdk` package to `Azure.Functions.Sdk` by making the following changes to the project file. This migration doesn't require changes to your application code, _Program.cs_ file, function classes, or _host.json_ file.

1. Change the `Sdk` attribute on the `Project` element from `Microsoft.NET.Sdk` to `Azure.Functions.Sdk/1.0.0`.
1. Remove the `Microsoft.Azure.Functions.Worker.Sdk` package reference.
1. Keep the `Microsoft.Azure.Functions.Worker` package reference and update it to a version supported by your target framework.
1. Remove the `OutputType` property. The new SDK sets it automatically.
1. Remove the `AzureFunctionsVersion` property. The new SDK defaults to Functions runtime version 4.x.
1. Remove the `FunctionsEnableWorkerIndexing` property. Worker indexing is always enabled, and setting this property causes [AZFW0110](https://learn.microsoft.com/en-us/azure/azure-functions/errors-diagnostics/msbuild-sdk-rules/azfw0110).

The following example shows a project before migration:

```xml
<Project Sdk="Microsoft.NET.Sdk">
    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
        <AzureFunctionsVersion>v4</AzureFunctionsVersion>
        <OutputType>Exe</OutputType>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="2.52.0" />
        <PackageReference Include="Microsoft.Azure.Functions.Worker.Sdk" Version="2.0.7" />
        <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore" Version="2.1.0" />
    </ItemGroup>
</Project>
```

The following example shows the same project after migration:

```xml
<Project Sdk="Azure.Functions.Sdk/1.0.0">
    <PropertyGroup>
        <TargetFramework>net10.0</TargetFramework>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="2.52.0" />
        <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Http.AspNetCore" Version="2.1.0" />
    </ItemGroup>
</Project>
```

After you update the project file, run the project to restore and build it and to verify that the Functions host starts and discovers your functions:

```dotnetcli
dotnet run
```

### Generated extension project

During restore, `Azure.Functions.Sdk` generates an _azure_functions.g.csproj_ helper project in the _obj_ directory. This project resolves the extension assemblies required by the Functions host. Don't build, edit, or reference this generated project directly. For more information, see [AZFW0109](https://learn.microsoft.com/en-us/azure/azure-functions/errors-diagnostics/msbuild-sdk-rules/azfw0109).

Restore the function project directly so that the post-restore hook generates and restores the extension project. Restoring a solution or traversal project doesn't invoke this hook automatically. If your build restores a solution or traversal project, follow the remediation in [AZFW0108](https://learn.microsoft.com/en-us/azure/azure-functions/errors-diagnostics/msbuild-sdk-rules/azfw0108).

The SDK has the following extension metadata limitations:

- Attributes that derive from `WebJobsStartupAttribute` aren't discovered. The SDK recognizes direct uses of `WebJobsStartupAttribute` and `FunctionsStartupAttribute`.
- `ExtensionInformationAttribute` metadata from project-to-project references isn't used.

#### Version 2.x

The 2.x versions of the core packages change the supported frameworks and bring in support for new .NET APIs from these later versions. When updating to the 2.x versions, note the following changes:

- Starting with version 2.0.0 of [Microsoft.Azure.Functions.Worker.Sdk], or when you use `Azure.Functions.Sdk`:
    - The SDK includes default configurations for [SDK container builds](https://learn.microsoft.com/en-us/dotnet/core/docker/publish-as-container).
    - The SDK includes support for [`dotnet run`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-run) when [Azure Functions Core Tools](<../functions_run_local/_index.md>) is installed. On Windows, install Core Tools through a mechanism other than npm.
- Starting with version 2.0.0 of [Microsoft.Azure.Functions.Worker]:
    - This version adds support for `IHostApplicationBuilder`. Some examples in this guide include tabs to show alternatives using `IHostApplicationBuilder`. These examples require the 2.x versions.
    - Service provider scope validation is included by default if run in a development environment. This behavior matches ASP.NET Core.
    - The `EnableUserCodeException` option is enabled by default. The property is now marked as obsolete.
    - The `IncludeEmptyEntriesInMessagePayload` option is enabled by default. With this option enabled, trigger payloads that represent collections always include empty entries. For example, if a message is sent without a body, an empty entry is still present in `string[]` for the trigger data. The inclusion of empty entries facilitates cross-referencing with metadata arrays which the function may also reference. You can disable this behavior by setting `IncludeEmptyEntriesInMessagePayload` to `false` in the `WorkerOptions` service configuration.
    - The `ILoggerExtensions` class is renamed to `FunctionsLoggerExtensions`. The rename prevents an ambiguous call error when using `LogMetric()` on an `ILogger` instance.
    - For apps that use `HttpResponseData`, the `WriteAsJsonAsync()` method no longer sets the status code to `200 OK`. In 1.x, this behavior overrode other error codes that you set.
- The 2.x versions drop .NET 5 TFM support.

### Extension packages

Because .NET isolated worker process functions use different binding types, they require a unique set of binding extension packages. 

You find these extension packages under [Microsoft.Azure.Functions.Worker.Extensions](https://www.nuget.org/packages?q=Microsoft.Azure.Functions.Worker.Extensions).
