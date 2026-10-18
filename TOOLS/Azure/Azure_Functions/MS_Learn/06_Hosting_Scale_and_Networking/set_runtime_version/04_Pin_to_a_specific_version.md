---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/set_runtime_version/04_Pin_to_a_specific_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to target Azure Functions runtime versions - Pin to a specific version

[← View the current runtime version](<03_View_the_current_runtime_version.md>) · [Update the managed Linux image →](<05_Update_the_managed_Linux_image.md>) · section 4/5 of [How to target Azure Functions runtime versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to specify the runtime version of a function app hosted in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version](https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you use the `FUNCTIONS_EXTENSION_VERSION` app setting to target the runtime version used by a given function app. If you specify only the major version (`~4`), the function app automatically updates to new minor versions of the runtime as they become available. Minor version updates are automatic because new minor versions aren't likely to introduce changes that break your functions.
Linux apps use the [`linuxFxVersion` site setting](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>) along with `FUNCTIONS_EXTENSION_VERSION` to determine the correct Linux base image in which to run your functions. When you create a new function app on Linux, the runtime automatically chooses the correct base image for you based on the runtime version of your language stack.
Pinning to a specific runtime version restarts your function app.
When you specify a specific minor version (such as `4.0.12345`) in `FUNCTIONS_EXTENSION_VERSION`, you pin the function app to that specific version of the runtime until you explicitly choose to move back to automatic version updates. Only pin to a specific minor version long enough to resolve any issues with your function app that prevent you from targeting the major version. Older minor versions are regularly removed from the production environment. When your function app is pinned to a minor version that is later removed, your function app runs on the closest existing version instead of the version set in `FUNCTIONS_EXTENSION_VERSION`. [App Service announcements](https://github.com/Azure/app-service-announcements/issues) announce minor version removals.

> **Note**
> When you try to publish from Visual Studio to an app that is pinned to a specific minor version of the runtime, a dialog prompts you to update to the latest version or cancel the publish. To avoid this check when you must use a specific minor version, add the `<DisableFunctionExtensionVersionUpdate>true</DisableFunctionExtensionVersionUpdate>` property in your `.csproj` file.

Use one of these methods to temporarily pin your app to a specific version of the runtime:

**Azure portal**

To view and update the runtime version currently used by a function app, follow these steps:

1. In the [Azure portal](https://portal.azure.com), browse to your function app.

1. Expand **Settings**, and then select **Configuration**.

1. In the **Function runtime settings** tab, note the **Runtime version**. In this example, the version is set to `~4`.

    ![Screenshot that shows how to view the runtime version.](<../../_media/functions_view_runtime_version_4_56fdf3.png>)

3. To pin your app to a specific minor version, in the left pane, expand **Settings**, and then select **Environment variables**.

4. From the **App settings** tab, select **FUNCTIONS_EXTENSION_VERSION**, change **Value** to your required minor version, and then select **Apply**.

5. Select **Apply**, and then select **Confirm** to apply the changes and restart the app.

**Azure CLI**

Update the `FUNCTIONS_EXTENSION_VERSION` app setting in the function app by using the [az functionapp config appsettings set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings) command.

```azurecli-interactive
az functionapp config appsettings set --name <FUNCTION_APP> \
--resource-group <RESOURCE_GROUP> \
--settings FUNCTIONS_EXTENSION_VERSION=<VERSION>
```

Replace `<FUNCTION_APP>` with the name of your function app and `<RESOURCE_GROUP>` with the name of the resource group for your function app. Also, replace `<VERSION>` with the specific minor version you temporarily need to target.

Select **Open Cloud Shell** in the preceding code example to run the command in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview). You can also run the [Azure CLI locally](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to execute this command. When running locally, you must first run [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) to sign in.

**Azure PowerShell**

Use this script to pin the Functions runtime:

```azurepowershell-interactive
Update-AzFunctionAppSetting -Name "<FUNCTION_APP>" -ResourceGroupName "<RESOURCE_GROUP>" -AppSetting @{"FUNCTIONS_EXTENSION_VERSION" = "<VERSION>"} -Force
```

Replace `<FUNCTION_APP>` with the name of your function app and `<RESOURCE_GROUP>` with the name of the resource group for your function app. Also, replace `<VERSION>` with the specific minor version you temporarily need to target. You can verify the updated value of the `FUNCTIONS_EXTENSION_VERSION` setting in the returned hash table.

---

The function app restarts after the change is made to the application setting.
To pin your function app to a specific runtime version on Linux, set a version-specific base image URL in the [`linuxFxVersion` site setting][`linuxFxVersion`] in the format `DOCKER|<PINNED_VERSION_IMAGE_URI>`.

> **Important**
> Pinned function apps on Linux don't receive regular security and host functionality updates. Unless recommended by a support professional, use the [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>) setting and a standard [`linuxFxVersion`] value for your language and version, such as `Python|3.12`. For valid values, see the [`linuxFxVersion` reference article][`linuxFxVersion`].
>
> Pinning to a specific runtime isn't currently supported for Linux function apps running in a Consumption plan.

The following example shows the [`linuxFxVersion`] value required to pin a Node.js 22 function app to a specific runtime version of 4.14.0.3:

`DOCKER|mcr.microsoft.com/azure-functions/node:4.14.0.3-node22`

When needed, a support professional can provide you with a valid base image URI for your application.

Use the following Azure CLI commands to view and set the [`linuxFxVersion`]. You can't currently set [`linuxFxVersion`] in the portal or by using Azure PowerShell:

+ To view the current runtime version, use the [az functionapp config show](https://learn.microsoft.com/en-us/cli/azure/functionapp/config) command:

    ```azurecli-interactive
    az functionapp config show --name <function_app> \
    --resource-group <my_resource_group> --query 'linuxFxVersion' -o tsv
    ```

    In this code, replace `<function_app>` with the name of your function app. Also, replace `<my_resource_group>` with the name of the resource group for your function app. The current value of [`linuxFxVersion`] is returned.

+ To update the [`linuxFxVersion`] setting in the function app, use the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config) command:

    ```azurecli-interactive
    az functionapp config set --name <FUNCTION_APP> \
    --resource-group <RESOURCE_GROUP> \
    --linux-fx-version <LINUX_FX_VERSION>
    ```

    Replace `<FUNCTION_APP>` with the name of your function app. Also, replace `<RESOURCE_GROUP>` with the name of the resource group for your function app. Finally, replace `<LINUX_FX_VERSION>` with the value of a specific image provided to you by a support professional.

You can run these commands from the [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview) by choosing **Open Cloud Shell** in the preceding code examples. You can also use the [Azure CLI locally](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to execute this command after executing [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) to sign in.

The function app restarts after the change is made to the site config.
