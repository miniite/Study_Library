---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_vs_code/03_Create_your_local_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy function code to Azure using Visual Studio Code - Create your local project

[← Install or update Core Tools](<02_Install_or_update_Core_Tools.md>) · [Create and build your function →](<04_Create_and_build_your_function.md>) · section 3/12 of [Quickstart: Create and deploy function code to Azure using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/12)** - Learn how to create a function, then publish the local code project to serverless hosting in Azure Functions using the Azure Functions extension in Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you use Visual Studio Code to create a local Azure Functions project in your preferred language. Later in the article, you update, run, and then publish your function code to Azure.

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette. Search for and run the command `Azure Functions: Create New Project...`.

1. Choose the directory location for your project workspace and choose **Select**. You should either create a new folder or choose an empty folder for the project workspace. Don't choose a project folder that is already part of a workspace.

1. Provide the following information at the prompts:
    ::: zone pivot="programming-language-csharp"

    |Prompt|Selection|
    |--|--|
    |**Select a language**|Choose `C#`.|
    |**Select a .NET runtime**|Choose `.NET 8.0 LTS`.|
    |**Select a template for your project's first function**|Choose `HTTP trigger`.|
    |**Provide a function name**|Type `HttpExample`.|
    |**Provide a namespace** | Type `My.Functions`. |
    |**Authorization level**|Choose `Function`, which requires an access key to call your function endpoint. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ::: zone-end
    ::: zone pivot="programming-language-java" 

    |Prompt|Selection|
    |--|--|
    |**Select a language**| Choose `Java`.|
    |**Select a version of Java**| Choose `Java 8`,  `Java 11`, `Java 17`, `Java 21` or `Java 25`, the Java version on which your functions run in Azure. Choose a Java version that you've verified locally. |
    | **Provide a group ID** | Choose `com.function`. |
    | **Provide an artifact ID** | Choose `myFunction`. |
    | **Provide a version** | Choose `1.0-SNAPSHOT`. |
    | **Provide a package name** | Choose `com.function`. |
    | **Provide an app name** | Choose `myFunction-12345`. |
    |**Select a template for your project's first function**| Choose `HTTP trigger`.|
    | **Select the build tool for Java project** | Choose `Maven`. |
    |**Select how you would like to open your project**| Choose `Open in current window`.|

    ::: zone-end
    ::: zone pivot="programming-language-javascript" 

    |Prompt|Selection|
    |--|--|
    |**Select a language**|Choose `JavaScript`.|
    |**Select a JavaScript programming model**|Choose `Model V4`.|
    |**Select a template for your project's first function**|Choose `HTTP trigger`.|
    |**Provide a function name**|Type `HttpExample`.|
    |**Authorization level**|Choose `Function`, which requires an access key to call your function endpoint. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ::: zone-end
    ::: zone pivot="programming-language-typescript" 

    |Prompt|Selection|
    |--|--|
    |**Select a language**|Choose `TypeScript`.|
    |**Select a JavaScript programming model**|Choose `Model V4`.|
    |**Select a template for your project's first function**|Choose `HTTP trigger`.|
    |**Provide a function name**|Type `HttpExample`.|
    |**Authorization level**|Choose `Function`, which requires an access key to call your function endpoint. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ::: zone-end
    ::: zone pivot="programming-language-python" 

    |Prompt|Selection|
    |--|--|
    |**Select a language**| Choose `Python`.|
    |**Select a Python interpreter to create a virtual environment**| Choose your preferred Python interpreter. If an option isn't shown, type in the full path to your Python binary.|
    |**Select a template for your project's first function** | Choose `HTTP trigger`. |
    |**Name of the function you want to create**| Enter `HttpExample`.|
    |**Authorization level**| Choose `FUNCTION`, which requires an access key to call your function endpoint. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|
    |**Select how you would like to open your project** | Choose `Open in current window`.|

    ::: zone-end
    ::: zone pivot="programming-language-powershell" 

    |Prompt|Selection|
    |--|--|
    |**Select a language for your function project**|Choose `PowerShell`.|
    |**Select a template for your project's first function**|Choose `HTTP trigger`.|
    |**Provide a function name**|Type `HttpExample`.|
    |**Authorization level**|Choose `Function`, which requires an access key to call your function endpoint. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ::: zone-end
    ::: zone pivot="programming-language-other"

    |Prompt|Selection|
    |--|--|
    |**Select a language for your function project**|Choose `Custom Handler`.|
    |**Select a template for your project's first function**|Choose `HTTP trigger`.|
    |**Provide a function name**|Type `HttpExample`.|
    |**Authorization level**|Choose `Function`, which requires an access key to call your function endpoint. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|
    |**Select how you would like to open your project**|Choose `Open in current window`.|

    ::: zone-end

    Using this information, Visual Studio Code generates a code project for Azure Functions with an HTTP trigger function endpoint. You can view the local project files in the Explorer. To learn more about files that are created, see [Generated project files](<../../04_Languages_and_Development/functions_develop_vs_code/02_Create_an_Azure_Functions_project.md#generated-project-files>).
 
4. In the local.settings.json file, update the `AzureWebJobsStorage` setting as in the following example:

    ```json
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    ```
    
    This setting tells the local Functions host to use the storage emulator for the storage connection required by the Python v2 model. When you publish your project to Azure, this setting uses the default storage account instead. If you use an Azure Storage account during local development, set your storage account connection string here.

## Start the emulator

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette. In the command palette, search for and select `Azurite: Start`.

1. Check the bottom bar and verify that Azurite emulation services are running. If so, you can now run your function locally.
