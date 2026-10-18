---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_maven_intellij/05_Deploy_your_project_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first Java function in Azure using IntelliJ - Deploy your project to Azure

[← Create the function app in Azure](<04_Create_the_function_app_in_Azure.md>) · [Manage function apps from IDEA →](<06_Manage_function_apps_from_IDEA.md>) · section 5/6 of [Create your first Java function in Azure using IntelliJ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use IntelliJ to create an HTTP-triggered Java function and then run it in a serverless environment in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To deploy your project to Azure, follow these steps:

1. Select and expand the Azure icon in IntelliJ Project explorer, then select **Deploy to Azure -> Deploy to Azure Functions**.

   ![Deploy project to Azure.](<../../_media/deploy_functions_to_azure_4f193e.png>)

1. You can select the function app from the previous section. To create a new one, select **+** on the **Function** line. Type in the function app name and choose the proper platform. Here, you can accept the default value. Select **OK** and the new function app you created is automatically selected. Select **Run** to deploy your functions.

   ![Create function app in Azure.](<../../_media/deploy_functions_create_app_834c2a.png>)

   ![Deploy function app to Azure log.](<../../_media/deploy_functions_log_c19d3d.png>)
