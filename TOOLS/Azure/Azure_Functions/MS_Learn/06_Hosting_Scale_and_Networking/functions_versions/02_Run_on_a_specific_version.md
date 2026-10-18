---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_versions/02_Run_on_a_specific_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare Azure Functions runtime versions - Run on a specific version

[← Levels of support + Languages](<01_Levels_of_support_Languages.md>) · [Minimum extension versions →](<03_Minimum_extension_versions.md>) · section 2/5 of [Compare Azure Functions runtime versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how Azure Functions supports multiple versions of the runtime, and understand the differences between them and how to choose the one that's right for you.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [`FUNCTIONS_EXTENSION_VERSION`](<../../11_Reference/functions_app_settings/_index.md>) application setting determines the version of the Functions runtime that published apps use in Azure. In some cases and for certain languages, other settings might apply.  

By default, function apps created in the Azure portal, by the Azure CLI, or from Visual Studio tools are set to version 4.x. If an existing app uses an earlier runtime version, migrate it to version 4.x.

### Migrate existing function apps

When your app has existing functions, you must take precautions before moving to a later major runtime version. The following articles detail breaking changes between major versions, including language-specific breaking changes. They also provide you with step-by-step instructions for a successful migration of your existing function app. 

+ [Migrate from runtime version 3.x to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4) 
+ [Migrate from runtime version 1.x to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-1-version-4)
> **Important**
> Don't arbitrarily change the `FUNCTIONS_EXTENSION_VERSION` setting. Other app settings and your function code might also need to change. For existing function apps, follow the [migration instructions](#migrate-existing-function-apps).

### Pin to a specific minor version

To resolve issues that your function app could have when running on the latest major version, you must temporarily pin your app to a specific minor version. Pinning gives you time to get your app running correctly on the latest major version. The way that you pin to a minor version differs between Windows and Linux. To learn more, see [How to target Azure Functions runtime versions](<../set_runtime_version/_index.md>).

Older minor versions are periodically removed from Functions. For the latest news about Azure Functions releases, including the removal of specific older minor versions, monitor [Azure App Service announcements](https://github.com/Azure/app-service-announcements/issues).
