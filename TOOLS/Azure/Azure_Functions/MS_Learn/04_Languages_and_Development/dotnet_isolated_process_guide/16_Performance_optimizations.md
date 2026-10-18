---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/16_Performance_optimizations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Performance optimizations

[← Logging](<15_Logging.md>) · [Deploy to Azure Functions →](<17_Deploy_to_Azure_Functions.md>) · section 16/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section outlines options you can enable that improve performance around [cold start](<../../05_Triggers_and_Bindings/event_driven_scaling/02_Cold_start.md#cold-start>).

In general, your app should use the latest versions of its core dependencies. At a minimum, update your project as follows:

1. Upgrade [Microsoft.Azure.Functions.Worker] to version 1.19.0 or later.
1. Use `Azure.Functions.Sdk` version 1.0.0 or later as the project SDK.
1. Add a framework reference to `Microsoft.AspNetCore.App`, unless your app targets .NET Framework.

The following snippet shows this configuration in the context of a project file:

```xml
  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="1.21.0" />
  </ItemGroup>
```

### Placeholders

Placeholders are a platform capability that improves cold start for apps targeting .NET 8 or later. To use this optimization, explicitly enable placeholders by following these steps:

1. Update your project configuration to use the latest dependency versions, as detailed in the previous section.

1. Set the [`WEBSITE_USE_PLACEHOLDER_DOTNETISOLATED`](<../../11_Reference/functions_app_settings/_index.md>) application setting to `1`. Use this [az functionapp config appsettings set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-set) command:

    ```azurecli
    az functionapp config appsettings set -g <groupName> -n <appName> --settings 'WEBSITE_USE_PLACEHOLDER_DOTNETISOLATED=1'
    ```

    In this example, replace `<groupName>` with the name of the resource group, and replace `<appName>` with the name of your function app. 
 
1. Make sure that the [`netFrameworkVersion`](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#netframeworkversion>) property of the function app matches your project's target framework, which must be .NET 8 or later. Use the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command:

    ```azurecli
    az functionapp config set -g <groupName> -n <appName> --net-framework-version <framework>
    ```

    In this example, also replace `<framework>` with the appropriate version string, such as `10`, according to your target .NET version.
        
1. Make sure that your function app is configured to use a 64-bit process. Use this [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command:

    ```azurecli
    az functionapp config set -g <groupName> -n <appName> --use-32bit-worker-process false
    ```

> **Important**
> When setting the [`WEBSITE_USE_PLACEHOLDER_DOTNETISOLATED`](<../../11_Reference/functions_app_settings/_index.md>) to `1`, you must set all other function app configurations correctly. Otherwise, your function app might fail to start.

### Optimized executor 

The function executor is a component of the platform that causes invocations to run. An optimized version of this component is enabled by default starting with version 1.16.2 of the SDK. No other configuration is required.

### ReadyToRun

You can compile your function app as [ReadyToRun binaries](https://learn.microsoft.com/en-us/dotnet/core/deploying/ready-to-run). ReadyToRun is a form of ahead-of-time compilation that can improve startup performance and help reduce the effect of cold starts when running in a [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>). ReadyToRun is available in .NET 8 and later versions and requires [version 4.0 or later](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>) of the Azure Functions runtime.

ReadyToRun requires you to build the project against the runtime architecture of the hosting app. When these architectures aren't aligned, your app encounters an error at startup. Select your runtime identifier from this table:

|Operating System | App is 32-bit<sup>1</sup> | Runtime identifier |
|-|-|-|
| Windows | True | `win-x86` |
| Windows | False | `win-x64` |
| Linux | True | N/A (not supported) |
| Linux | False | `linux-x64` | 

<sup>1</sup> Only 64-bit apps are eligible for some other performance optimizations.

To check if your Windows app is 32-bit or 64-bit, run the following CLI command, substituting `<group_name>` with the name of your resource group and `<app_name>` with the name of your application. An output of "true" indicates that the app is 32-bit, and "false" indicates 64-bit.

```azurecli
 az functionapp config show -g <group_name> -n <app_name> --query "use32BitWorkerProcess"
```

You can change your application to 64-bit with the following command, using the same substitutions:

```azurecli
az functionapp config set -g <group_name> -n <app_name> --use-32bit-worker-process false`
```

To compile your project as ReadyToRun, update your project file by adding the `<PublishReadyToRun>` and `<RuntimeIdentifier>` elements. The following example shows a configuration for publishing to a Windows 64-bit function app.

```xml
<PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
  <PublishReadyToRun>true</PublishReadyToRun>
</PropertyGroup>
```

If you don't want to set the `<RuntimeIdentifier>` as part of the project file, you can also configure this setting as part of the publishing gesture itself. For example, with a Windows 64-bit function app, the .NET CLI command is:

```dotnetcli
dotnet publish --runtime win-x64
```

In Visual Studio, set the **Target Runtime** option in the publish profile to the correct runtime identifier. When set to the default value of **Portable**, ReadyToRun isn't used.
