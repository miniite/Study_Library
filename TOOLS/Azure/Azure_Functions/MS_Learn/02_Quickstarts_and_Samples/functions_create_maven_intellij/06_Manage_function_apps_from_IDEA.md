---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_maven_intellij/06_Manage_function_apps_from_IDEA"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first Java function in Azure using IntelliJ - Manage function apps from IDEA

[← Deploy your project to Azure](<05_Deploy_your_project_to_Azure.md>) · [overview ↑](<_index.md>) · section 6/6 of [Create your first Java function in Azure using IntelliJ](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to use IntelliJ to create an HTTP-triggered Java function and then run it in a serverless environment in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-maven-intellij); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage your function apps with **Azure Explorer** in your IDEA, follow these steps:

1. Select **Function App** to see all your function apps listed.

   ![View function apps in explorer.](<../../_media/explorer_view_functions_eab95c.png>)

1. Select one of your function apps, then right-click and select **Show Properties** to open the detail page.

   ![Show function app properties.](<../../_media/explorer_functions_show_properties_ff246c.png>)

1. Right-click your **HttpTrigger-Java** function app, then select **Trigger Function in Browser**. You should see that the browser is opened with the trigger URL.

   ![Screenshot shows a browser with the U R L.](<../../_media/explorer_trigger_functions_5f665f.png>)

## Add more functions to the project

To add more functions to your project, follow these steps:

1. Right-click the package **org.example.functions** and select **New -> Azure Function Class**.

   ![Add functions to the project entry.](<../../_media/add_functions_entry_98b99c.png>)

1. Fill in the class name **HttpTest** and select **HttpTrigger** in the create function class wizard, then select **OK** to create. In this way, you can create new functions as you want.

   ![Screenshot shows the Create Function Class dialog box.](<../../_media/add_functions_trigger_880a2f.png>)

   ![Add functions to the project output.](<../../_media/add_functions_output_8e7e06.png>)

## Cleaning up functions

Select one of your function apps using **Azure Explorer** in your IDEA, then right-click and select **Delete**. This command might take several minutes to run. When it's done, the status refreshes in **Azure Explorer**.

![Screenshot shows Delete selected from a context menu.](<../../_media/delete_function_06e5f1.png>)

## Next steps

You've created a Java project with an HTTP triggered function, run it on your local machine, and deployed it to Azure. Now, extend your function by continuing to the following article:

> [!div class="nextstepaction"]
> [Adding an Azure Storage queue output binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-java)
