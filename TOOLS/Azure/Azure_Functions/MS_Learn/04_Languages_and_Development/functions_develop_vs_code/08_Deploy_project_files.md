---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/08_Deploy_project_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Deploy project files

[← Create an Azure Container Apps deployment](<07_Create_an_Azure_Container_Apps_dep.md>) · [Get the URL of an HTTP triggered function in Azure →](<09_Get_the_URL_of_an_HTTP_triggered_f.md>) · section 8/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Set up [continuous deployment](<../../08_Deployment_and_Integration/functions_continuous_deployment/_index.md>) so that your function app in Azure updates when you update source files in the connected source location. You can also deploy your project files from Visual Studio Code. When you publish from Visual Studio Code, you can use [ZIP deployment](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>).

> **Important**
> Deploying to an existing function app always overwrites the contents of that app in Azure.

1. In the command palette, enter and then select **Azure Functions: Deploy to Function App**.  

1. Select the function app you just created. When prompted about overwriting previous deployments, select **Deploy** to deploy your function code to the new function app resource.

1. When deployment is completed, select **View Output** to view the creation and deployment results, including the Azure resources that you created. If you miss the notification, select the bell icon in the lower-right corner to see it again.

    ![Screenshot of the View Output window.](<../../_media/function_create_notifications_01417a.png>)
