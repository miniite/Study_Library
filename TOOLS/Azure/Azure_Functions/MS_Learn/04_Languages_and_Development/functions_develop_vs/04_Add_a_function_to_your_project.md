---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs/04_Add_a_function_to_your_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio - Add a function to your project

[← Configure the project for local development](<03_Configure_the_project_for_local_de.md>) · [Add bindings →](<05_Add_bindings.md>) · section 4/11 of [Develop Azure Functions using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In C# class library functions, the bindings that the functions use are defined by applying attributes in the code. When you create your function triggers from the provided templates, the trigger attributes are applied for you. 

1. In **Solution Explorer**, right-click your project node and select **Add** > **New Azure Function**. 

1. In the **Add New Item** dialog, select **Azure Function**, and then select **Add**.

1. Select a trigger, and then set the required binding properties. If you select a Storage service trigger and you want to configure the connection, select the checkbox for configuring the trigger connection. The following example shows the settings for creating a Queue Storage trigger function.

   ![Screenshot of the New Azure Function dialog for a queue trigger, with the connection string name set to QueueStorage and the queue to myqueue-items.](<../../_media/functions_visual_studio_tools_create_que_6e9bae.png>)

1. Select **Add**. If you select the checkbox for configuring a storage connection in the previous step, the **Connect to dependency** page appears. Select an Azurite storage emulator or **Azure Storage**, and then select **Next**.
   - If you select an Azurite storage emulator, the **Connect to Storage Azurite emulator** page appears. Take the following steps:
     1. Select **Next**.
     1. On the **Summary of changes** page, select **Finish**. Visual Studio configures the dependency and creates the trigger class.
   - If you select **Azure Storage**, the **Connect to Azure Storage** page appears. Take the following steps:
     1. Select a storage account, and then select **Next**. Visual Studio tries to connect to your Azure account and retrieve an endpoint.
     1. Select **Next**.
     1. On the **Summary of changes** page, select **Finish**. Visual Studio configures the dependency and creates the trigger class.

   This trigger example uses an application setting for the storage connection with a key named `QueueStorage`. This key, stored in the [local.settings.json file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>), either references the Azurite emulator or a Storage account.

1. Examine the newly added class. For example, the following C# class represents a basic Queue Storage trigger function: 
   ::: zone pivot="isolated"  
   A `Run()` method is attributed with `Function`. This attribute indicates that the method is the entry point for the function.

   :::code language="csharp" source="~/functions-quickstart-templates/Functions.Templates/Templates/QueueTrigger-CSharp-Isolated/QueueTriggerCSharp.cs" :::
   ::: zone-end  
   ::: zone pivot="in-proc"  
   A static `Run()` method is attributed with `FunctionName`. This attribute indicates that the method is the entry point for the function.

   :::code language="csharp" source="~/functions-quickstart-templates/Functions.Templates/Templates/QueueTrigger-CSharp-4.x/QueueTriggerCSharp.cs" :::
   ::: zone-end  

A binding-specific attribute is applied to each binding parameter supplied to the entry point method. The attribute takes the binding information as parameters.

In the preceding code, the first parameter has a `QueueTrigger` attribute applied, which indicates a Queue Storage trigger function. The queue name and connection string setting name are passed as parameters to the `QueueTrigger` attribute. In your class:

- The queue name parameter should match the name of the queue you use in an earlier step to create the trigger, such as `myqueue-items`.
- The connection string setting name should match the one you use in an earlier step to create the trigger, such as `QueueStorage`.

For more information, see [Azure Queue storage trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue_trigger/_index.md>).

Use the preceding procedure to add more functions to your function app project. Each function in the project can have a different trigger, but a function must have exactly one trigger. For more information, see [Azure Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).
