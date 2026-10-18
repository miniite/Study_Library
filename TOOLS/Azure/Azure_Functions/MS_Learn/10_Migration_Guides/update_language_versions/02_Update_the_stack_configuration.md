---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/update_language_versions/02_Update_the_stack_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update language stack versions in Azure Functions - Update the stack configuration

[← Prepare your function app](<01_Prepare_your_function_app.md>) · [Verify the update →](<03_Verify_the_update.md>) · section 2/4 of [Update language stack versions in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Find out how to update the version of the native language used by a function app in Azure Functions, including configurations with multiple slots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions](https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The way that you update the stack configuration depends on whether your function app runs on Windows or on Linux in Azure.

When you use a [staging slot](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>), make sure to target your updates to the correct slot.

> **Important**
> Before you upgrade a Linux Consumption plan app from PowerShell 7.4 to PowerShell 7.6, you must first [migrate the app to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex). PowerShell 7.4 is the last version supported on the Linux Consumption plan.

**Windows**

Use the following steps to update the Java version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.
 
1. On the **General settings** tab, update **Java Version** to the desired version.  

1. Select **Save**. When you're notified about a restart, select **Continue**. 
Use the following steps to update the .NET version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **.NET Version** to the desired version. 

1. Select **Save**. When you're notified about a restart, select **Continue**.  
Use the following steps to update the Node.js version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **Node.js Version** to the desired version. 

1. Select **Save**. When you're notified about a restart, select **Continue**. This change updates the [`WEBSITE_NODE_DEFAULT_VERSION`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-app-settings#website_node_default_version) application setting.  
Use the following steps to update the PowerShell version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **PowerShell Core Version** to the desired version. 

1. Select **Save**. When you're notified about a restart, select **Continue**.

The portal doesn't support Python apps on Windows. Go to the **Linux** tab instead.

**Linux**

> **Note**
> If you have a function app on Linux that's hosted in a [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), [Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>), or a [Dedicated (App Service)](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) plan, you can use the Azure portal to update your function app. But if you have a function app on Linux that's hosted in a [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>), use the [Azure CLI](<02_Update_the_stack_configuration.md#update-the-stack-configuration>). 
>
> The ability to run your apps on Linux in a Consumption plan is planned for retirement. For more information, see [Azure Functions Consumption plan hosting](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>).

Use the following steps to update the Java version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.
 
1. On the **General settings** tab, update **Java Version** to the desired version.  

1. Select **Save**. When you're notified about a restart, select **Continue**. 
Use the following steps to update the .NET version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **.NET Version** to the desired version. 

1. Select **Save**. When you're notified about a restart, select **Continue**.  
Use the following steps to update the Node.js version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **Node.js Version** to the desired version. 

1. Select **Save**. When you're notified about a restart, select **Continue**. This change updates the [`WEBSITE_NODE_DEFAULT_VERSION`](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-app-settings#website_node_default_version) application setting.  
Use the following steps to update the PowerShell version:

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **PowerShell Core Version** to the desired version. 

1. Select **Save**. When you're notified about a restart, select **Continue**.

1. In the [Azure portal](https://portal.azure.com), locate and select your function app. On the side menu, select **Settings** > **Configuration**. If you have a staging slot, select the specific slot.

1. On the **General settings** tab, update **Python Version** to the desired version.

   > **Note**
   > You can't change the Python version when your function app runs in a Consumption plan.  

1. Select **Save**. When you're notified about a restart, select **Continue**. 

**Windows**

Python function apps aren't supported on Windows. Go to the **Linux** tab instead.

Run the [az functionapp list-runtimes](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-list-runtimes) command to view the supported version values for your language. Then, run the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command to update the language version of your function app:

Run the [az functionapp list-runtimes](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-list-runtimes) command to view the supported version values for .NET on the isolated worker model:

```azurecli
az functionapp list-runtimes --os "windows" --query "[?runtime == 'java'].{Version:version}" --output table

az functionapp config set --java-version "<VERSION>" --name "<FUNCTION_APP_NAME>" --resource-group "<RESOURCE_GROUP_NAME>" --slot "staging"  
```

```azurecli
az functionapp list-runtimes --os "windows" --query "[?runtime == 'dotnet-isolated'].{Version:version}" --output table
```

Run the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command to update the .NET version of your function app:

```azurecli
az functionapp config set --net-framework-version "v<VERSION>.0" --name "<FUNCTION_APP_NAME>" --resource-group "<RESOURCE_GROUP_NAME>" --slot "staging"  
```

Use the [az functionapp list-runtimes](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-list-runtimes) command to view the supported version values for your language stack (Node.js). Then, run the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command to update the Node.js version of your function app:

```azurecli
az functionapp list-runtimes --os "windows" --query "[?runtime == 'node'].{Version:version}" --output table

az functionapp config appsettings set --name "<FUNCTION_APP_NAME>" --resource-group "<RESOURCE_GROUP_NAME>" --settings "WEBSITE_NODE_DEFAULT_VERSION=~<VERSION>" --slot "staging"  
```

```azurecli
az functionapp list-runtimes --os "windows" --query "[?runtime == 'powershell'].{Version:version}" --output table

az functionapp config set --powershell-version "<VERSION>" --name "<FUNCTION_APP_NAME>" --resource-group "<RESOURCE_GROUP_NAME>" --slot "staging"  
```

In the preceding command, replace `<FUNCTION_APP_NAME>` and `<RESOURCE_GROUP_NAME>` with the name of your function app and resource group, respectively. Also replace `<VERSION>` with the supported language version to which you're updating. If you aren't using a staging slot, remove the `--slot` parameter.

**Linux**

> **Note**
> You can't change the Python version when your function app runs in a Consumption plan. 

Run the [az functionapp list-runtimes](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-list-runtimes) command to view the supported [linuxFxVersion](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>) site setting for your language version:

Run the [az functionapp list-runtimes](https://learn.microsoft.com/en-us/cli/azure/functionapp#az-functionapp-list-runtimes) command to view the supported [linuxFxVersion](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>) site setting for your language stack version:

```azurecli
az functionapp list-runtimes --os linux --query "[?runtime == 'java'].{Version:version, linuxFxVersion:linux_fx_version}" --output table
```

```azurecli
az functionapp list-runtimes --os linux --query "[?runtime == 'dotnet-isolated'].{Version:version, linuxFxVersion:linux_fx_version}" --output table
```

```azurecli
az functionapp list-runtimes --os linux --query "[?runtime == 'node'].{Version:version, linuxFxVersion:linux_fx_version}" --output table
```

```azurecli
az functionapp list-runtimes --os linux --query "[?runtime == 'python'].{Version:version, linuxFxVersion:linux_fx_version}" --output table
```

```azurecli
az functionapp list-runtimes --os linux --query "[?runtime == 'powershell'].{Version:version, linuxFxVersion:linux_fx_version}" --output table
```

Run the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command to update the site setting for the new language version of your function app: 

Run the [az functionapp config set](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command to update the site setting for the new stack version of your function app:

```azurecli
az functionapp config set --linux-fx-version "<LANGUAGE|VERSION>" --name "<FUNCTION_APP_NAME>" --resource-group "<RESOURCE_GROUP_NAME>" --slot "staging"  
```

In the preceding command, replace `<FUNCTION_APP_NAME>` and `<RESOURCE_GROUP_NAME>` with the name of your function app and resource group, respectively. Also replace `<LANGUAGE|VERSION>` with the `linuxFxVersion` value for your update. If you aren't using a staging slot, remove the `--slot` parameter.

---

Your function app restarts after you update the version.

> **Note**
> During the restart, your function app is unavailable for a brief period, typically 30-60 seconds. If you update a production function app directly (without using a staging slot), plan for this downtime during a maintenance window. The restart terminates any in-flight requests, and new requests fail until the app restarts successfully.
