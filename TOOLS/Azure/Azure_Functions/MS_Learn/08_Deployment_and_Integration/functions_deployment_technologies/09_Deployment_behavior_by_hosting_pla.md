---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/09_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - Local Git

[← Deployment behavior by hosting plan - Source control](<08_Deployment_behavior_by_hosting_pla.md>) · [Deployment behavior by hosting plan - FTPS →](<10_Deployment_behavior_by_hosting_pla.md>) · section 9/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use local Git to push code from your local machine to Azure Functions by using Git.

>**How to use it:** Follow the instructions in [Local Git deployment to Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/deploy-local-git).

>**When to use it:** To reduce the chance of errors, avoid using deployment methods that require the additional step of [manually syncing triggers](#trigger-syncing). Use [zip deployment](<../deployment_zip_push/_index.md>) when possible.

>**Where app content is stored:** The file system stores app content. The file system might be backed by Azure Files from the storage account you specify when creating the function app.
