---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/06_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - External package URL

[← Deployment behavior by hosting plan - ZIP deployment](<05_Deployment_behavior_by_hosting_pla.md>) · [Deployment behavior by hosting plan - Docker container →](<07_Deployment_behavior_by_hosting_pla.md>) · section 6/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use an external package URL when you want to manually control how deployments happen. You're responsible for uploading a ready-to-run .zip package that contains your built app content to blob storage and referencing this external URL as an application setting on your function app. Whenever your app restarts, it fetches the package, mounts it, and [runs from the package](<../deployment_zip_push/07_Run_functions_from_the_deployment.md#run-from-an-external-package-url>).

>**How to use it:** Add [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) to your application settings. The value of this setting should be a blob URL pointing to the location of the specific package you want your app to run. You can add settings either [in the portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) or [by using the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-set).
>
>If you use Azure Blob Storage, your function app can access the container either by using a managed identity-based connection or with a [shared access signature (SAS)](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/storage-explorer/vs-azure-tools-storage-manage-with-storage-explorer#generate-a-sas-in-storage-explorer). The option you choose affects what kind of URL you use as the value for `WEBSITE_RUN_FROM_PACKAGE`. Managed identity is recommended for overall security and because SAS tokens expire and must be manually maintained.
>
>Whenever you deploy the package file that a function app references, you must [manually sync triggers](#trigger-syncing), including the initial deployment. When you change the contents of the package file and not the URL itself, you must also restart your function app to sync triggers. For configuration steps, see [Run from an external package URL](<../deployment_zip_push/07_Run_functions_from_the_deployment.md#run-from-an-external-package-url>).

>**When to use it:** External package URL is the only supported deployment method for apps running on the Linux Consumption plan when you don't want a [remote build](#remote-build) to occur. This method is also the recommended deployment technology when you [create your app without Azure Files](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/07_Create_an_app_without_Azure_Files.md#create-an-app-without-azure-files>). For scalable apps running on Linux, you should instead consider [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) hosting.

>**Where app content is stored:** You are responsible for uploading your app content to blob storage. You can use any blob storage account, though Azure Blob Storage is recommended.
