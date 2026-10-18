---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/update_language_versions/01_Prepare_your_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update language stack versions in Azure Functions - Prepare your function app

[← overview](<_index.md>) · [Update the stack configuration →](<02_Update_the_stack_configuration.md>) · section 1/4 of [Update language stack versions in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Find out how to update the version of the native language used by a function app in Azure Functions, including configurations with multiple slots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions](https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you update the stack configuration for your function app in Azure, complete the tasks in the following sections.

### Review dependencies

Before updating language versions, review these potential dependencies:

- **Extension bundles**: Verify that your `host.json` file references a compatible [extension bundle version](<../../05_Triggers_and_Bindings/functions_bindings_register.md#extension-bundles>). Version 4.x bundles are recommended for most scenarios.
- **Binding extensions**: Update any explicit binding extension references to versions compatible with your new language version.

- **Package dependencies**: Review and update all package dependencies to versions that support your target language version.

- **Local tools**: Ensure your local development tools, such as Azure Functions Core Tools, SDKs, and IDEs, support the new language version.

### Verify your function app locally

Test and verify your function app code locally on the new target version.

Use these steps to update the project on your local computer:

1. Ensure that the [target version of the .NET SDK is installed](https://dotnet.microsoft.com/download/dotnet).

   If you're targeting a preview version, see [Functions guidance for preview .NET versions](<../../04_Languages_and_Development/dotnet_isolated_process_guide/19_Preview_NET_versions.md#preview-net-versions>) to ensure that the version is supported. Using .NET previews might require more steps.

1. Update the project SDK to the latest version of [Azure.Functions.Sdk](https://www.nuget.org/packages/Azure.Functions.Sdk/) and update your explicit [Microsoft.Azure.Functions.Worker](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker/) reference to the latest version.

1. Update your project's target framework to the new version. For C# projects, you must update the `<TargetFramework>` element in the *.csproj* file. For more information about your version, see [Target frameworks](https://learn.microsoft.com/en-us/dotnet/standard/frameworks).

   Changing your project's target framework might also require changes to parts of your toolchain, outside project code. For example, in Visual Studio Code, you might need to update the `azureFunctions.deploySubpath` extension setting in your user settings or your project's *.vscode/settings.json* file. Check for any dependencies on the framework version that exist outside your project code, as part of build steps or a continuous integration and continuous delivery (CI/CD) pipeline.

1. Make any updates to your project code that the new .NET version requires. Check the version's release notes for specific information. You can also use the [.NET Upgrade Assistant](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview) to help update your code in response to changes across major versions.

After you make those changes, rebuild your project and test it to confirm your function app runs as expected.

### Move to the latest Functions runtime

Make sure your function app runs on the latest version of the Functions runtime (version 4.x). You can determine the runtime version either in the Azure portal or by using the Azure CLI.

**Azure portal**

Use these steps to determine your Functions runtime version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**.

1. Go to the **Function runtime settings** tab and check the **Runtime version** value. Your function app should run on version 4.x of the Functions runtime (`~4`).

**Azure CLI**

Use the [az functionapp config appsettings list](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-list) command to check your runtime version: 

```azurecli
az functionapp config appsettings list --name "<FUNCTION_APP_NAME>" --resource-group "<RESOURCE_GROUP_NAME>"  
```

The `FUNCTIONS_EXTENSION_VERSION` setting sets the runtime version. A value of `~4` means that your function app is already running on the latest minor version of the latest major version (4.x). 

---

If you need to update your function app to version 4.x, see [Migrate apps from Azure Functions version 1.x to version 4.x](<../migrate_version_1_version_4/_index.md>) or [Migrate apps from Azure Functions version 3.x to version 4.x](<../migrate_version_3_version_4/_index.md>). Follow the instructions in those articles rather than just changing the `FUNCTIONS_EXTENSION_VERSION` setting.

### Publish function app updates

If you updated your function app to run correctly on the new version, publish the function app updates before you update the stack configuration for your function app. 

> **Tip**
> To streamline the update process, minimize downtime for your function apps, and provide a potential version for rollback, publish your updated function app to a staging slot. For more information, see [Azure Functions deployment slots](<../../08_Deployment_and_Integration/functions_deployment_slots/05_Add_a_slot.md#add-a-slot>). 

When you publish your updated function app to a staging slot, make sure to follow the slot-specific update instructions in the rest of this article. You later swap the updated staging slot into production.

### Consider using slots

Before updating your function app's language version, create a [deployment slot](<../../08_Deployment_and_Integration/functions_deployment_slots/05_Add_a_slot.md#add-a-slot>) to use for testing and deployment. This approach minimizes downtime and provides an easy rollback option if issues occur. The examples in this article use a staging slot named `staging`.

**Flex Consumption plan**: Slots aren't currently supported. You should first verify your updated code in a non-production function app. When deploying to a running app, you might be able to use the rolling update strategy. For more information, see [Site update strategies in Flex Consumption](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>).
