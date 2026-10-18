---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/supported_languages/03_Language_support_details"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported languages in Azure Functions - Language support details

[← Managed Linux images for affected existing apps](<02_Managed_Linux_images_for_affected.md>) · [overview ↑](<_index.md>) · section 3/3 of [Supported languages in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Find out which languages are supported for developing function apps in Azure, the support level of the various language versions, and end-of-support dates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table shows which languages supported by Functions can run on Linux or Windows. It also indicates whether there's support for editing each language in the Azure portal. The language is based on the **Runtime stack** option you select when you [create your function app in the Azure portal](<../functions_create_function_app_portal/_index.md>). This value is the same as the `--worker-runtime` option that you specify when you use the `func init` command in Azure Functions Core Tools.

| Language | Runtime stack | Linux | Windows | In-portal editing<sup>1</sup> |
|:--- |:-- |:--|:--- |:--- |
| [C# (isolated worker model)](<../dotnet_isolated_process_guide/_index.md>) |.NET|✓ |✓ | |
| [C# (in-process model)](<../functions_dotnet_class_library/_index.md>)|.NET|✓ |✓ | <sup>2</sup> |
| [JavaScript](<../functions_reference_node/_index.md>) | Node.js |✓ |✓ | ✓ |
| [Python](<../functions_reference_python/_index.md>) | Python |✓ |X|✓ <sup>1</sup> |
| [Java](<../functions_reference_java/_index.md>) | Java |✓ |✓ | |
| [PowerShell](<../functions_reference_powershell/_index.md>) |PowerShell Core |✓ |✓ |✓ |
| [TypeScript](<../functions_reference_node/_index.md>) | Node.js |✓ |✓ |  |
| [Go (Preview)](<../functions_reference_go/_index.md>) | Go |✓ | | |
| [Rust/other](<../functions_custom_handlers/_index.md>) | Custom Handlers |✓ |✓ | |

1. In-portal editing isn't currently supported when running in the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>). When in-portal editing isn't available, you must instead [develop your function apps locally](<../functions_develop_local/01_Local_development_environments.md#local-development-environments>).
2. Although we recommend local development for C# apps, you can use the portal to develop and test C# script functions that use the in-process model. For more information, see [Create a C# script app](<../functions_reference_csharp/03_Create_a_C_script_app.md#create-a-c-script-app>).
3. In-portal editing for Python is only supported when running in the Consumption plan. 
 
> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

For more information on operating system and language support, see [Operating system support](<../../01_Overview_and_Resources/functions_scale/_index.md>).

For more information about how to maintain full-support coverage while running your function apps in Azure, see [Azure Functions language stack support policy](<../../01_Overview_and_Resources/language_support_policy.md>).

### Language major version support

Functions provides a guarantee of support for the major versions of supported programming languages. For most languages, there are minor or patch versions released to update a supported major version. Examples of minor or patch versions include Python 3.9.1 and Node 14.17. After new minor versions of supported languages become available, the minor versions used by your function apps are automatically upgraded to these newer minor or patch versions.

> **Note**
> Functions can remove the support of older minor versions after a new minor version is available. For this reason, you shouldn't pin your function apps to a specific minor or patch version of a programming language.

## Custom handlers

Custom handlers are lightweight web servers that receive events from the Functions host. You can implement a custom handler in any language that supports HTTP primitives. As a result, you can use custom handlers to create function apps in languages that aren't officially supported. For more information, see [Azure Functions custom handlers](<../functions_custom_handlers/_index.md>).

## Language extensibility

The Functions runtime is designed to offer [language extensibility](https://github.com/Azure/azure-functions-host/wiki/Language-Extensibility). The JavaScript, Java, and Python languages are built with this extensibility.

## ODBC driver support

The following table lists the support that Open Database Connectivity (ODBC) driver versions offer for Python function apps:

| Driver version | Python version |
| ---- | ---- |
| ODBC driver 18 | ≥ Python 3.11 |
| ODBC driver 17 | ≤ Python 3.10 |

## Next steps

**Isolated worker model**

> [!div class="nextstepaction"]
> [.NET isolated worker process reference](<../dotnet_isolated_process_guide/_index.md>).

**In-process model**

> [!div class="nextstepaction"]
> [In-process C# developer reference](<../functions_dotnet_class_library/_index.md>)

---

> [!div class="nextstepaction"]
> [Java developer reference](<../functions_reference_java/_index.md>)
> [!div class="nextstepaction"]
> [Node.js developer reference](<../functions_reference_node/_index.md>)
> [!div class="nextstepaction"]
> [PowerShell developer reference](<../functions_reference_powershell/_index.md>)
> [!div class="nextstepaction"]
> [Python developer reference](<../functions_reference_python/_index.md>)
> [!div class="nextstepaction"]
> [Go developer reference](<../functions_reference_go/_index.md>)
