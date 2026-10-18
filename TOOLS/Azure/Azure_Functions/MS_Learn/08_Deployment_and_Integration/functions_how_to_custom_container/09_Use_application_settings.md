---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/09_Use_application_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Use application settings

[← Use Container Apps workload profiles](<08_Use_Container_Apps_workload_profil.md>) · [Enable continuous deployment to Azure →](<10_Enable_continuous_deployment_to_Az.md>) · section 9/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you work with application settings for containerized function apps in the standard way. For more information, see [Use application settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>).

Keep these considerations in mind when you configure application settings:

- Don't use the `WEBSITE_RUN_FROM_PACKAGE` app setting for a containerized function app. This setting applies to package-based code deployments. When you convert an existing code-based function app to use a custom container, remove `WEBSITE_RUN_FROM_PACKAGE`. Otherwise, the Functions host might continue to use content from the previously deployed package instead of the content in your container image.
- By default, a containerized function app monitors port 80 for incoming requests. If your app must use a different port, use the [`WEBSITES_PORT` application setting](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings#custom-containers) to change this port.

*[variant: container-apps]*

## Enable continuous deployment to Azure

When you host your containerized function app on Azure Container Apps, there are two ways to set up continuous deployment from a source code repository:

- [Azure Pipelines](<../functions_how_to_azure_devops.md#deploy-a-container>)
- [GitHub Actions](<../functions_how_to_github_actions/_index.md>)

You aren't currently able to continuously deploy containers based on image changes in a container registry. You must instead use these source-code based continuous deployment pipelines.

*[variant: azure-functions]*
