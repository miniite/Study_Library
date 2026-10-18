---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/25_WEBSITE_RUN_FROM_PACKAGE"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_RUN\_FROM\_PACKAGE

[← WEBSITE\_OVERRIDE\_STICKY\_DIAGNOSTICS\_SETTINGS](<24_WEBSITE_OVERRIDE_STICKY_DIAGNOSTIC.md>) · [WEBSITE\_SKIP\_CONTENTSHARE\_VALIDATION →](<26_WEBSITE_SKIP_CONTENTSHARE_VALIDATI.md>) · section 25/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Enables your function app to run from a package file, which can be locally mounted or deployed to an external URL. 

|Key|Sample value|
|---|------------|
|WEBSITE\_RUN\_FROM\_PACKAGE|`1`|

Valid values are either a URL that resolves to the location of an external deployment package file, or `1`. When set to `1`, the package must be in the `d:\home\data\SitePackages` folder. When you use zip deployment with `WEBSITE_RUN_FROM_PACKAGE` enabled, the package is automatically uploaded to this location. For more information, see [Run functions from the deployment package](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-functions-from-the-deployment-package>).

Don't use this setting for a container deployment. When you convert an existing code-based function app to use a custom container, remove `WEBSITE_RUN_FROM_PACKAGE` so that the Functions host uses the content in your container image. For more information, see [Use application settings with containerized function apps](<../../08_Deployment_and_Integration/functions_how_to_custom_container/09_Use_application_settings.md#use-application-settings>).

When you use `WEBSITE_RUN_FROM_PACKAGE=<URL>`, the URL must resolve to the package file location in an accessible storage location, such as an Azure Blob Storage container. The container must be private to prevent unauthorized access, which requires you to use either a shared access signature (SAS) in the URL or Microsoft Entra ID authentication to allow access. Using Microsoft Entra ID with managed identities is recommended. 

This is an example of setting `WEBSITE_RUN_FROM_PACKAGE` to the URL of a deployment package in an Azure Blob Storage container:
`WEBSITE_RUN_FROM_PACKAGE=https://contosostorageaccount.blob.core.windows.net/mycontainer/mypackage.zip`

When using SAS, you append the token to the URL as a query parameter.  

When you [deploy a package from Azure Blob Storage by using a user-assigned managed identity](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#fetch-a-package-from-azure-blob-storage-by-using-a-managed-identity>), you must also set [`WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID`](#website_run_from_package_blob_mi_resource_id) to the resource ID of the user-assigned managed identity. When you deploy from an external package URL, you must also manually sync triggers. For more information, see [Trigger syncing](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#trigger-syncing>).

## WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID

Indicates the resource ID of a user-assigned managed identity that's used when accessing a deployment package from an external Azure Blob Storage container secured using Microsoft Entra ID. This setting requires that [`WEBSITE_RUN_FROM_PACKAGE`](#website_run_from_package) be set to the URL of the deployment package in a private container. 

Setting `WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID=SystemAssigned` is the same as omitting the setting, in which case the system-assigned managed identity for the app is used.
