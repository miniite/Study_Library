---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_dotnet_class_library/01_Supported_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop legacy C# class library functions using Azure Functions - Supported versions

[← overview](<_index.md>) · [Functions class library project →](<02_Functions_class_library_project.md>) · section 1/15 of [Develop legacy C# class library functions using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/15)** - Understand how to use C# to develop and publish code as class libraries that run in-process with the Azure Functions runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Versions of the Functions runtime support specific versions of .NET. To learn more about Functions versions, see [Azure Functions runtime versions overview](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions). Version support also depends on whether your functions run in-process or isolated worker process. 

>**Note**
>To learn how to change the Functions runtime version used by your function app, see [view and update the current runtime version](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/set-runtime-version#view-the-current-runtime-version).

The following table shows the highest level of .NET or .NET Framework that can be used with a specific version of Functions.

| Functions runtime version | [Isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide) | [In-process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library)<sup>3</sup> |
| ---- | --- | ---- |
| Functions 4.x<sup>1</sup> | .NET 10<sup>4</sup><br/>.NET 9.0<br/>.NET 8.0<br/>.NET Framework 4.8<sup>2</sup> | .NET 8.0 |

<sup>1</sup> .NET 6 was previously supported on both models but reached the [end of official support] on November 12, 2024. .NET 7 was previously supported on the isolated worker model but reached the [end of official support] on May 14, 2024. 

<sup>2</sup> The build process also requires the [.NET SDK](https://dotnet.microsoft.com/download).

<sup>3</sup> Support ends for the in-process model on November 10, 2026. For more information, see [this support announcement](https://aka.ms/azure-functions-retirements/in-process-model). For continued full support, you should  [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-dotnet-to-isolated-model).

<sup>4</sup> You can't run .NET 10 apps on Linux in the Consumption plan. To run on Linux, you should instead use the [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan). For step-by-step migration instructions, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex).

For the latest news about Azure Functions releases, including the removal of specific older minor versions, monitor [Azure App Service announcements](https://github.com/Azure/app-service-announcements/issues).

[end of official support]: https://dotnet.microsoft.com/platform/support/policy

### Updating to target .NET 8

Apps using the in-process model can target .NET 8 by following the steps outlined in this section. However, if you choose to exercise this option, you should still begin planning your [migration to the isolated worker model](<../../10_Migration_Guides/migrate_dotnet_to_isolated_model/_index.md>) in advance of [support ending for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model).

Many apps can change the configuration of the function app in Azure without updates to code or redeployment. To run .NET 8 with the in-process model, three configurations are required:

- The [application setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) `FUNCTIONS_WORKER_RUNTIME` must be set with the value "dotnet".
- The application setting `FUNCTIONS_EXTENSION_VERSION` must be set with the value "~4".
- The application setting `FUNCTIONS_INPROC_NET8_ENABLED` must be set with the value "1".
- You must [update the stack configuration](<../../10_Migration_Guides/update_language_versions/02_Update_the_stack_configuration.md#update-the-stack-configuration>) to reference .NET 8.

Support for .NET 8 still uses version 4.x of the Functions runtime, and no change to the configured runtime version is required.

To update your local project, first make sure you're using the latest versions of local tools. Then ensure that the project references [version 4.4.0 or later of Microsoft.NET.Sdk.Functions](https://www.nuget.org/packages/Microsoft.NET.Sdk.Functions/4.4.0). You can then change your `TargetFramework` to "net8.0". You must also update `local.settings.json` to include both `FUNCTIONS_WORKER_RUNTIME` set to "dotnet" and `FUNCTIONS_INPROC_NET8_ENABLED` set to "1".

The following example is a minimal `project` file with these changes:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <AzureFunctionsVersion>v4</AzureFunctionsVersion>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Sdk.Functions" Version="4.4.0" />
  </ItemGroup>
  <ItemGroup>
    <None Update="host.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
    <None Update="local.settings.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
      <CopyToPublishDirectory>Never</CopyToPublishDirectory>
    </None>
  </ItemGroup>
</Project>
```

The following example is a minimal `local.settings.json` file with these changes:

```json
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "UseDevelopmentStorage=true",
        "FUNCTIONS_INPROC_NET8_ENABLED": "1",
        "FUNCTIONS_WORKER_RUNTIME": "dotnet"
    }
}
```

If your app uses [`Microsoft.Azure.DurableTask.Netherite.AzureFunctions`](https://www.nuget.org/packages/Microsoft.Azure.DurableTask.Netherite.AzureFunctions), ensure it targets version 1.5.3 or later. Due to a behavior change in .NET 8, apps with older versions of the package throw an ambiguous constructor exception.

You might need to make other changes to your app based on the version support of its other dependencies.

Version 4.x of the Functions runtime provides equivalent functionality for .NET 6 and .NET 8. The in-process model doesn't include other features or updates that integrate with new .NET 8 capabilities. For example, the runtime doesn't support keyed services. To take full advantage of the latest .NET 8 capabilities and enhancements, you must [migrate to the isolated worker model](<../../10_Migration_Guides/migrate_dotnet_to_isolated_model/_index.md>).
