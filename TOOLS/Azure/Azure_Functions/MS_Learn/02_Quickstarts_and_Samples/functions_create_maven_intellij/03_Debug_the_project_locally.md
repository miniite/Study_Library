---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_maven_intellij/03_Debug_the_project_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first Java function in Azure using IntelliJ - Debug the project locally

[← Run the project locally](<02_Run_the_project_locally.md>) · [Create the function app in Azure →](<04_Create_the_function_app_in_Azure.md>) · section 3/6 of [Create your first Java function in Azure using IntelliJ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use IntelliJ to create an HTTP-triggered Java function and then run it in a serverless environment in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To debug the project locally, follow these steps:

1. Select the **Debug** button in the toolbar. If you don't see the toolbar, enable it by choosing **View** > **Appearance** > **Toolbar**.

   ![Local debug function app button.](<../../_media/local_debug_functions_button_edc0c0.png>)

1. Select line 20 of the file *src/main/java/org/example/functions/HttpTriggerJava.java* to add a breakpoint. Access the endpoint `http://localhost:7071/api/HttpTriggerJava?name=Azure` again and you should find that the breakpoint is hit. You can then try more debug features like **Step**, **Watch**, and **Evaluation**. Stop the debug session by selecting **Stop**.

   ![Local debug function app break.](<../../_media/local_debug_functions_break_ea86a6.png>)
