---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/07_Create_an_app_without_Azure_Files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Create an app without Azure Files

[← Host ID considerations](<06_Host_ID_considerations.md>) · [Mount file shares →](<08_Mount_file_shares.md>) · section 7/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Files service provides a shared file system that supports high-scale scenarios. When your function app runs in an Elastic Premium plan or on Windows in a Consumption plan, an Azure Files share is created by default in your storage account. Functions can use this share for features such as log streaming and as a shared app-content location. The deployment location depends on the deployment technology and app configuration. For example, an app that uses an [external package URL](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-from-an-external-package-url>) runs its package from the configured URL instead of the Azure Files share.

Using Azure Files requires a connection string, which you store in your app settings as [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>). Azure Files doesn't currently support identity-based connections. If your scenario requires that you don't store any secrets in app settings, you must remove your app's dependency on Azure Files. You can avoid this dependency by creating your app without the default Azure Files dependency.

> **Note**
> You should also consider running your function app in the Flex Consumption plan, which provides greater control over the deployment package, including the ability to use managed identity connections. For more information, see [Configure deployment settings](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>).

To run your app without the Azure Files share, you must meet the following requirements:

- You must [deploy your package to an Azure Blob Storage container that doesn't allow anonymous access](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-from-an-external-package-url>) and set the package's Blob Storage URL as the [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) app setting.

- To avoid storing a deployment credential in the package URL, [grant the function app's managed identity access to the package](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#fetch-a-package-from-azure-blob-storage-by-using-a-managed-identity>). When you use a user-assigned identity, also set [`WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID`](<../../11_Reference/functions_app_settings/_index.md>). If you can't use managed identity, use a shared access signature (SAS) URL and renew it before the SAS expires.

- To remove the connection string for the default host storage account from your app settings, [configure `AzureWebJobsStorage` to use a managed identity](<../manage_connections/03_Define_connections.md#define-connections>).

- You must manually update the deployment package and maintain the deployment package URL. For information about restarting the app and synchronizing triggers when you update the package, see [Run from an external package URL](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-from-an-external-package-url>).

You should also note the following considerations:

- Your app can't rely on a shared writable file system.
- Portal editing isn't supported.
- Log streaming experiences in clients such as the Azure portal default to file system logs. You should instead rely on Application Insights logs.

If the preceding requirements suit your scenario, you can proceed to create a function app without Azure Files. Create an app without the `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` and `WEBSITE_CONTENTSHARE` app settings in one of these ways: 

- Bicep/ARM templates: remove the two app settings from the ARM template or Bicep file and then deploy the app by using the modified template.
- The Azure portal: clear **Add an Azure Files connection** in the **Storage** tab when you create the app in the Azure portal.

Azure Files is used to enable dynamic scale-out for Functions. Scaling could be limited when you run your app without Azure Files in the Elastic Premium plan and Consumption plans running on Windows. 

Flex Consumption doesn't depend on an Azure Files content share. It uses configurable Blob deployment storage and supports managed identity connections. For more information, see [Configure deployment settings](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>).

Dedicated plan apps don't have the default Azure Files content-share dependency described in this section.

Functions on Azure Container Apps don't have the default Azure Files content-share dependency described in this section.
