---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/set_runtime_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to target Azure Functions runtime versions

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to specify the runtime version of a function app hosted in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version](https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A function app runs on a specific version of the Azure Functions runtime. By default, you create function apps in the latest 4.x version of the Functions runtime. Your function apps are supported only when they run on a [supported major version](<../functions_versions/_index.md>). This article explains how to configure a function app in Azure to target, or _pin_ to, a specific version of the Functions runtime, when required.

## Sections (read in order)

1. [Considerations](<01_Considerations.md>)
2. [Update your runtime version](<02_Update_your_runtime_version.md>)
3. [View the current runtime version](<03_View_the_current_runtime_version.md>)
4. [Pin to a specific version](<04_Pin_to_a_specific_version.md>)
5. [Update the managed Linux image](<05_Update_the_managed_Linux_image.md>)
