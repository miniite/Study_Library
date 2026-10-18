---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/set_runtime_version/02_Update_your_runtime_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to target Azure Functions runtime versions - Update your runtime version

[← Considerations](<01_Considerations.md>) · [View the current runtime version →](<03_View_the_current_runtime_version.md>) · section 2/5 of [How to target Azure Functions runtime versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to specify the runtime version of a function app hosted in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version](https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When possible, always run your function apps on the latest supported version of the Azure Functions runtime. If your function app is currently running on an older version of the runtime, migrate your app to version 4.x.

When your app has existing functions, you must take precautions before moving to a later major runtime version. The following articles detail breaking changes between major versions, including language-specific breaking changes. They also provide you with step-by-step instructions for a successful migration of your existing function app. 

+ [Migrate from runtime version 3.x to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4) 
+ [Migrate from runtime version 1.x to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-1-version-4)

To determine your current runtime version, see [View the current runtime version](#view-the-current-runtime-version).
