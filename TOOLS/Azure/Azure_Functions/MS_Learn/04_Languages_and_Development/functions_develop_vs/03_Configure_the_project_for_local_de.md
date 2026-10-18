---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs/03_Configure_the_project_for_local_de"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio - Configure the project for local development

[← Work with app settings locally](<02_Work_with_app_settings_locally.md>) · [Add a function to your project →](<04_Add_a_function_to_your_project.md>) · section 3/11 of [Develop Azure Functions using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Functions runtime uses a Storage account internally. During development, you can use a valid Storage account for this internal account, or you can use the [Azurite emulator](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-use-azurite).

For all trigger types other than HTTP and webhooks, you need to set the value of the `Values.AzureWebJobsStorage` key in the *local.settings.json* file:

- For a Storage account, set the value to the connection string of your storage account.
- For the emulator, set the value to `UseDevelopmentStorage=true`.

If you use the emulator, change this setting to an actual storage account connection string before deployment. For more information, see [Local storage emulator](<../functions_develop_local/06_Local_storage_emulator.md#local-storage-emulator>).

To set the storage account connection string, take the following steps:

1. Sign in to the [Azure portal](https://portal.azure.com), and then go to your storage account.

1. Select **Security + networking** > **Access keys**. Under **key1**, copy the **Connection string** value.

1. In your Visual Studio project, open the *local.settings.json* file. Set the value of the `AzureWebJobsStorage` key to the connection string you copied.

1. Repeat the previous step to add unique keys to the `Values` array for any other connections required by your functions.
