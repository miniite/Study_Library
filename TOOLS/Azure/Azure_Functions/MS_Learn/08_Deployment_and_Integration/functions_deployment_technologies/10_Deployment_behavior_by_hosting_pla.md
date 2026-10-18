---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/10_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - FTPS

[← Deployment behavior by hosting plan - Local Git](<09_Deployment_behavior_by_hosting_pla.md>) · [Deployment behavior by hosting plan - In-portal editing →](<11_Deployment_behavior_by_hosting_pla.md>) · section 10/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use FTPS to directly transfer files to Azure Functions, but don't use this deployment method. When you aren't planning to use FTPS, disable it. To learn how in the Azure portal, see [Enforce FTPS](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/deploy-ftp#enforce-ftps).

>**How to use it:** Follow the instructions in [FTPS deployment settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/03_FTPS_deployment_settings.md#ftps-deployment-settings>) to get the URL and credentials you can use to deploy to your function app by using FTPS.

>**When to use it:** To reduce the chance of errors, avoid using deployment methods that require the additional step of [manually syncing triggers](#trigger-syncing). Use [zip deployment](<../deployment_zip_push/_index.md>) when possible.

>**Where app content is stored:** App content is stored on the file system. FTP/FTPS deployments fail when your app's file system is backed by Azure Files in the default host storage account. FTP/FTPS fails with Azure Files as mounted storage because of [FTP limitations](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-connect-to-azure-storage#limitations).
