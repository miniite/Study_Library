---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_cosmos_db_vs_cod/01_Configure_your_environment_Create"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Cosmos DB using Visual Studio Code - Configure your environment + Create your Azure Cosmos DB account

[← overview](<_index.md>) · [Update your function app settings →](<02_Update_your_function_app_settings.md>) · section 1/9 of [Connect Azure Functions to Azure Cosmos DB using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to connect Azure Functions to an Azure Cosmos DB account by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-cosmos-db-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Configure your environment

Before you get started, make sure to install the [Azure Databases extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-cosmosdb) for Visual Studio Code.

Now, you create an Azure Cosmos DB account as a [serverless account type](https://learn.microsoft.com/en-us/azure/cosmos-db/serverless). This consumption-based mode makes Azure Cosmos DB a strong option for serverless workloads. 

1. In Visual Studio Code, select **View** > **Command Palette...** then in the command palette search for `Azure Databases: Create Server...`

1. Provide the following information at the prompts:

    |Prompt| Selection|
    |--|--|
    |**Select an Azure Database Server**| Choose **Core (NoSQL)** to create a document database that you can query by using a SQL syntax or a Query Copilot ([Preview](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/query/how-to-enable-use-copilot)) converting natural language prompts to queries. [Learn more about the Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/introduction). |
    |**Account name**| Enter a unique name to identify your Azure Cosmos DB account. The account name can use only lowercase letters, numbers, and hyphens (-), and must be between 3 and 31 characters long.|
    |**Select a capacity model**| Select **Serverless** to create an account in [serverless](https://learn.microsoft.com/en-us/azure/cosmos-db/serverless) mode. 
    |**Select a resource group for new resources**| Choose the resource group where you created your function app in the [previous article](<../how_to_create_function_vs_code/_index.md>). |
    |**Select a location for new resources**| Select a geographic location to host your Azure Cosmos DB account. Use the location that's closest to you or your users to get the fastest access to your data. |

    After your new account is provisioned, a message is displayed in notification area.

## Create an Azure Cosmos DB database and container

1. Select the Azure icon in the Activity bar, expand **Resources** > **Azure Cosmos DB**, right-click (Ctrl+select on macOS) your account, and select **Create database...**.

1. Provide the following information at the prompts:

    |Prompt| Selection|
    |--|--|
    |**Database name** | Type `my-database`.|
    |**Enter and ID for your collection**| Type `my-container`. |
    |**Enter the partition key for the collection**|Type `/id` as the [partition key](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview).|

1. Select **OK** to create the container and database.
