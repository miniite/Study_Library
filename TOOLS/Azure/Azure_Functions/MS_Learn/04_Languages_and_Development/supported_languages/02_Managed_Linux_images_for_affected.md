---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/supported_languages/02_Managed_Linux_images_for_affected"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported languages in Azure Functions - Managed Linux images for affected existing apps

[← Languages by runtime version](<01_Languages_by_runtime_version.md>) · [Language support details →](<03_Language_support_details.md>) · section 2/3 of [Supported languages in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Find out which languages are supported for developing function apps in Azure, the support level of the various language versions, and end-of-support dates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Existing function apps keep their selected managed Linux image until you change the app configuration. If an existing Python 3.11 or Java 8, 11, or 17 app on an Elastic Premium or Dedicated (App Service) plan uses Debian Bullseye, use the following values to select a newer Linux distribution while retaining the same language version:

| Language version | Debian Bullseye value | Newer distribution | Newer image value |
| --- | --- | --- | --- |
| Python 3.11 | `Python\|3.11\|2.0` | Debian Bookworm | `Python\|3.11\|3.0` |
| Java 8 | `Java\|8\|2.0` | Ubuntu Noble | `Java\|8\|4.0` |
| Java 11 | `Java\|11\|2.0` | Ubuntu Noble | `Java\|11\|4.0` |
| Java 17 | `Java\|17\|2.0` | Ubuntu Noble | `Java\|17\|4.0` |

For instructions to test and change the managed image, see [Update the managed Linux image](<../../06_Hosting_Scale_and_Networking/set_runtime_version/05_Update_the_managed_Linux_image.md#update-the-managed-linux-image>). For apps on the Linux Consumption plan, [migrate to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex).
