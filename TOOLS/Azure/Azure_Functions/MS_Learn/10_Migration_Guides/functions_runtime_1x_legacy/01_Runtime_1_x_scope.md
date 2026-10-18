---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/01_Runtime_1_x_scope"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Runtime 1.x scope

[← overview](<_index.md>) · [Project and language differences →](<02_Project_and_language_differences.md>) · section 1/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions runtime 1.x reached end of support on September 14, 2026, and isn't supported for new or existing function apps. Runtime 1.x had the following characteristics:

- It ran only on Windows.
- It supported C# apps that targeted .NET Framework and JavaScript apps.
- C# apps ran in-process. Runtime 1.x didn't support the isolated worker model.
- It used version 1.x of Azure Functions Core Tools for local development. Core Tools 1.x runs only on Windows.
- The runtime included its supported bindings. Later runtime versions use separately versioned binding extensions or extension bundles.

## Runtime, extension, and programming model versions

The Azure Functions runtime version isn't the same as the versions used by binding extensions, extension bundles, or language programming models. A version label on another component doesn't indicate that an app uses Azure Functions runtime 1.x. For example:

- The Python v1 and v2 programming models run on runtime 4.x.
- The Node.js v3 and v4 programming models run on runtime 4.x.
- Extension bundle and binding extension package versions are independent of the runtime version.

## Migrate to runtime 4.x

To return an app to full support, [migrate it from runtime 1.x to runtime 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4). The migration guide covers these tasks:

- Identify apps that target runtime 1.x.
- Choose a supported target for C# or JavaScript.
- Update the project, bindings, app settings, and *host.json* file.
- Test the app locally and update the function app in Azure.

Don't change only the `FUNCTIONS_EXTENSION_VERSION` app setting. Runtime upgrades can require project, code, binding, and configuration changes.

## App settings specific to runtime 1.x

The deprecated `AzureWebJobsDashboard` setting is supported only by runtime 1.x. It contains an optional general-purpose storage account connection string used to store logs and display them in the **Monitor** tab in the Azure portal.

| Key | Sample value |
| --- | --- |
| `AzureWebJobsDashboard` | `DefaultEndpointsProtocol=https;AccountName=...` |

Runtime 1.x doesn't support the `AZURE_FUNCTIONS_ENVIRONMENT` app setting.

The `FUNCTIONS_EXTENSION_VERSION` value `~1` pins a function app to runtime 1.x. File-system key storage (`AzureWebJobsSecretStorageType=files`) is the default.

The `functionsRuntimeAdminIsolationEnabled` site property isn't available in runtime 1.x. The `FUNCTIONS_V2_COMPATIBILITY_MODE` setting doesn't apply to runtime 1.x apps.
