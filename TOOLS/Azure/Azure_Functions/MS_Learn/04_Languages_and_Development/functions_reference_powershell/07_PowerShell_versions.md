---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_powershell/07_PowerShell_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions PowerShell developer guide - PowerShell versions

[← PowerShell profile](<06_PowerShell_profile.md>) · [Dependency management →](<08_Dependency_management.md>) · section 7/12 of [Azure Functions PowerShell developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Understand how to develop functions by using PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows the PowerShell versions available to each major version of the Functions runtime, and the .NET version required:

| Functions version | PowerShell version | .NET version |
| --- | --- | --- |
| 4.x | PowerShell 7.6 | .NET 10 |
| 4.x | PowerShell 7.4 | .NET 8 |

PowerShell 7.6 is generally available on all Azure Functions hosting plans except Linux Consumption. Supported plans include Windows Consumption, Premium and Dedicated on Windows and Linux, and Flex Consumption.

You can see the current version by printing `$PSVersionTable` from any function.

To learn more about Azure Functions runtime support policy, refer to this [article](<../../01_Overview_and_Resources/language_support_policy.md>)

### Running local on a specific version

When you run PowerShell functions locally, you need to add the setting `"FUNCTIONS_WORKER_RUNTIME_VERSION" : "7.6"` to the `Values` array in the local.setting.json file in the project root. When running locally on PowerShell 7.6, your local.settings.json file looks like the following example:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "",
    "FUNCTIONS_WORKER_RUNTIME": "powershell",
    "FUNCTIONS_WORKER_RUNTIME_VERSION" : "7.6"
  }
}
```

> **Note**
> PowerShell 7.6 requires .NET 10.
>
> Specify both the major and minor version in `FUNCTIONS_WORKER_RUNTIME_VERSION`, such as `"7.6"`. The value `"~7"` refers to `"7.0.x"` and doesn't automatically upgrade your app to a later minor version.

### Changing the PowerShell version

Before changing the PowerShell version, test your app for compatibility and ensure that it runs on version 4.x of the Functions runtime. For more information, see [View the current runtime version](<../../06_Hosting_Scale_and_Networking/set_runtime_version/03_View_the_current_runtime_version.md#view-the-current-runtime-version>).

For migration guidance, check the [Azure Functions PowerShell worker wiki](https://github.com/Azure/azure-functions-powershell-worker/wiki).

Use the following steps to change the PowerShell version used by your function app. You can perform this operation either in the Azure portal or by using PowerShell.

**Portal**

1. In the [Azure portal](https://portal.azure.com), browse to your function app.

1. Under **Settings**, choose **Configuration**. In the **General settings** tab, locate the **PowerShell version**.

   

1. Choose your desired **PowerShell Core version** and select **Save**. When warned about the pending restart choose **Continue**. The function app restarts on the chosen PowerShell version. 

**PowerShell**

Run the following script to change the PowerShell version:

```powershell
Set-AzResource -ResourceId "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>/providers/Microsoft.Web/sites/<FUNCTION_APP>/config/web" -Properties @{  powerShellVersion  = '<VERSION>' } -Force -UsePatchSemantics

```

Replace `<SUBSCRIPTION_ID>`, `<RESOURCE_GROUP>`, and `<FUNCTION_APP>` with the ID of your Azure subscription, the name of your resource group, and function app, respectively. Replace `<VERSION>` with a [supported PowerShell version](#powershell-versions) for your hosting plan. You can verify the updated value of the `powerShellVersion` setting in `Properties` of the returned hash table.

---

The function app restarts after the change is made to the configuration.
