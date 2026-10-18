---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node/20_Node_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference - Node version

[← Scaling and concurrency](<19_Scaling_and_concurrency.md>) · [Environment variables →](<21_Environment_variables.md>) · section 20/24 of [Azure Functions Node.js developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/24)** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can see the current version that the runtime is using by logging `process.version` from any function. See [`supported versions`](#programming-model) for a list of Node.js versions supported by each programming model.

### Setting the Node version

The way that you upgrade your Node.js version depends on the OS on which your function app runs.

**Windows**

When it runs on Windows, set the Node.js version by using the [`WEBSITE_NODE_DEFAULT_VERSION`](<../../11_Reference/functions_app_settings/_index.md>) application setting. Update this setting either by using the Azure CLI or in the Azure portal.

**Linux**

When the function app runs on Linux, the [linuxFxVersion](<../../11_Reference/functions_app_settings/28_linuxFxVersion.md#linuxfxversion>) site setting determines the Node.js version. You can update this setting by using Azure CLI.

---

For more information about Node.js versions, see [Supported versions](#programming-model).

Before upgrading your Node.js version, make sure your function app is running on the latest version of the Azure Functions runtime. If you need to upgrade your runtime version, see [Migrate apps from Azure Functions version 3.x to version 4.x](<../../10_Migration_Guides/migrate_version_3_version_4/_index.md>).

**Azure CLI**

Run the Azure CLI [`az functionapp config appsettings set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-appsettings-set) command to update the Node.js version for your function app running on Windows:

```azurecli-interactive
az functionapp config appsettings set  --settings WEBSITE_NODE_DEFAULT_VERSION=~22 \
 --name <FUNCTION_APP_NAME> --resource-group <RESOURCE_GROUP_NAME>
```

This command sets the [`WEBSITE_NODE_DEFAULT_VERSION` application setting](<../../11_Reference/functions_app_settings/_index.md>) to the supported LTS version `~22`.

**Azure portal**

Use the following steps to change the Node.js version:

1. In the [Azure portal](https://portal.azure.com), locate your function app and select **Settings** > **Configuration** on the left-hand side.

1. Select the **Function runtime settings** tab and verify that your function app is running on the latest version of the Functions runtime. 

1. Select the **General settings** tab and update the **Node.js Version** to the latest version. Ideally, you have already locally verified that your functions run on the version you select. 

1. When notified about a restart, select **Continue**, and then select **Save**.

**Azure CLI**

Run the Azure CLI [`az functionapp config set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config#az-functionapp-config-set) command to update the Node.js version for your function app running on Linux:

```azurecli-interactive
az functionapp config set --linux-fx-version "node|22" --name "<FUNCTION_APP_NAME>" \
 --resource-group "<RESOURCE_GROUP_NAME>"
```

This command sets the base image of the Linux function app to Node.js version 22.

**Azure portal**

> **Note**
> You can't change the Node.js version in the Azure portal when your function app runs on Linux in a Consumption plan. Instead, use the Azure CLI.

For Premium and Dedicated plans, use the following steps to change the Node.js version:

1. In the [Azure portal](https://portal.azure.com), locate your function app and select **Settings** > **Configuration** on the left-hand side.

1. Select the **Function runtime settings** tab and verify that your function app is running on the latest version of the Functions runtime. 

1. Select the **General settings** tab and update the **Node.js Version** to the latest version. Ideally, you have already locally verified that your functions run on the version you select. 

1. When notified about a restart, select **Continue**, and then select **Save**.

---

After you make changes, your function app restarts. To learn more about Functions support for Node.js, see [Language runtime support policy](<../../01_Overview_and_Resources/language_support_policy.md>).

<a name="access-environment-variables-in-code"></a>
