---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_cosmos_db_vs_cod"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Cosmos DB using Visual Studio Code

**Learn page, split into 9 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect Azure Functions to an Azure Cosmos DB account by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you connect Azure services and other resources to functions without having to write your own integration code. These *bindings*, which represent both input and output, are declared within the function definition. Data from bindings is provided to the function as parameters. A *trigger* is a special type of input binding. Although a function has only one trigger, it can have multiple input and output bindings. To learn more, see [Azure Functions triggers and bindings concepts](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-triggers-bindings).

This article shows you how to use Visual Studio Code to connect [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/introduction) to the function you created in the previous quickstart article. The output binding that you add to this function writes data from the HTTP request to a JSON document stored in an Azure Cosmos DB container. 

Before you begin, you must complete the [quickstart: Create a C# function in Azure using Visual Studio Code](<../how_to_create_function_vs_code/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.
Before you begin, you must complete the [quickstart: Create a JavaScript function in Azure using Visual Studio Code](<../how_to_create_function_vs_code/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  

>**Note**
>This article supports [Node.js v4 for Functions](<../../04_Languages_and_Development/functions_reference_node/_index.md>).  
Before you begin, you must complete the [quickstart: Create a Python function in Azure using Visual Studio Code](<../how_to_create_function_vs_code/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.

## Sections (read in order)

1. [Configure your environment + Create your Azure Cosmos DB account](<01_Configure_your_environment_Create.md>)
2. [Update your function app settings](<02_Update_your_function_app_settings.md>)
3. [Register binding extensions](<03_Register_binding_extensions.md>)
4. [Add an output binding](<04_Add_an_output_binding.md>)
5. [Add code that uses the output binding](<05_Add_code_that_uses_the_output_bind.md>)
6. [Run the function locally](<06_Run_the_function_locally.md>)
7. [Run the function locally](<07_Run_the_function_locally.md>)
8. [Clean up resources](<08_Clean_up_resources.md>)
9. [Next steps](<09_Next_steps.md>)
