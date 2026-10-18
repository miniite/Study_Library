---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/update_language_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update language stack versions in Azure Functions

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions)

<!-- explainer:start -->
> **From Microsoft Learn** - Find out how to update the version of the native language used by a function app in Azure Functions, including configurations with multiple slots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions](https://learn.microsoft.com/en-us/azure/azure-functions/update-language-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, support for a language stack is limited to [specific versions](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>). As new versions become available, you might want to update your function apps to take advantage of new features. Support in Functions also ends for older versions and typically aligns with community end-of-support timelines. For more information, see the [language runtime support policy](<../../01_Overview_and_Resources/language_support_policy.md>). For supported versions of various languages, see [Languages by runtime version](<../../04_Languages_and_Development/supported_languages/01_Languages_by_runtime_version.md#languages-by-runtime-version>).

To help ensure your function apps continue to receive support, follow the instructions in this article to update them to the latest available versions. The way that you update your function app depends on several factors:

- The language you use to develop your function apps. Make sure to select your programming language at the top of this article. 
- The operating system on which your function app runs in Azure: Windows or Linux. 
- The [hosting plan](<../../01_Overview_and_Resources/functions_scale/_index.md>).

> **Note**
> This article shows you how to update the .NET version of a function app that uses the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>). If your function app uses the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), you must [migrate from the in-process model to the isolated worker model](<../migrate_dotnet_to_isolated_model/_index.md>) before November 10, 2026.

## Sections (read in order)

1. [Prepare your function app](<01_Prepare_your_function_app.md>)
2. [Update the stack configuration](<02_Update_the_stack_configuration.md>)
3. [Verify the update](<03_Verify_the_update.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
