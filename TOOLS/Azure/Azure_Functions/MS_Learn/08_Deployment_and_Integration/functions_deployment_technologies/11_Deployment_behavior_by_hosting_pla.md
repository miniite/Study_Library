---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/11_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - In-portal editing

[← Deployment behavior by hosting plan - FTPS](<10_Deployment_behavior_by_hosting_pla.md>) · [Deployment behavior by hosting plan - Container image deployment →](<12_Deployment_behavior_by_hosting_pla.md>) · section 11/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the portal-based editor, you can directly edit the files that are in your function app (essentially deploying every time you save your changes).

>**How to use it:** To edit your functions in the [Azure portal](https://portal.azure.com), you must [create your functions in the portal](<../../01_Overview_and_Resources/functions_get_started.md>). To preserve a single source of truth, using any other deployment method makes your function read-only and prevents continued portal editing. To return to a state in which you can edit your files in the Azure portal, you can manually turn the edit mode back to `Read/Write` and remove any deployment-related application settings (like [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>)).

>**When to use it:** The portal is a good way to get started with Azure Functions. Because of [development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>), you should use one of the following client tools for more advanced development work:
>
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
>+ [Azure Functions Core Tools (command line)](<../../04_Languages_and_Development/functions_run_local/_index.md>)
>+ [Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>)

>**Where app content is stored:** App content is stored on the file system, which might be backed by Azure Files from the storage account you specify when creating the function app.
