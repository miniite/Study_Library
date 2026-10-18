---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_maven_intellij/04_Create_the_function_app_in_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first Java function in Azure using IntelliJ - Create the function app in Azure

[← Debug the project locally](<03_Debug_the_project_locally.md>) · [Deploy your project to Azure →](<05_Deploy_your_project_to_Azure.md>) · section 4/6 of [Create your first Java function in Azure using IntelliJ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use IntelliJ to create an HTTP-triggered Java function and then run it in a serverless environment in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps create a function app and related resources in your Azure subscription:

1. In Azure Explorer in your IDEA, right-click **Function App** and then select **Create**.

1. Select **More Settings** and provide the following information at the prompts:

   | Prompt              | Selection                                                                                                   |
   |---------------------|-------------------------------------------------------------------------------------------------------------|
   | **Subscription**    | Choose the subscription to use.                                                                             |
   | **Resource Group**  | Choose the resource group for your function app.                                                            |
   | **Name**            | Specify the name for a new function app. Here you can accept the default value.                             |
   | **Platform**        | Select **Windows-Java 17** or another platform as appropriate.                                              |
   | **Region**          | For better performance, choose a [region](https://azure.microsoft.com/regions/) near you.                   |
   | **Hosting Options** | Choose the hosting options for your function app.                                                           |
   | **Plan**            | Choose the App Service plan pricing tier you want to use, or select **+** to create a new App Service plan. |

   > **Important**
   > To create your app in the Flex Consumption plan, select **Flex Consumption**. The [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) is currently in preview.

1. Select **OK**. A notification is displayed after your function app is created.
