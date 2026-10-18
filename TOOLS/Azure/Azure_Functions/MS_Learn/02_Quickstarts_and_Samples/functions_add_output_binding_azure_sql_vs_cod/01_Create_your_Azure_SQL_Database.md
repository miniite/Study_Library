---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_azure_sql_vs_cod/01_Create_your_Azure_SQL_Database"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-azure-sql-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure SQL Database using Visual Studio Code - Create your Azure SQL Database

[← overview](<_index.md>) · [Update your function app settings →](<02_Update_your_function_app_settings.md>) · section 1/9 of [Connect Azure Functions to Azure SQL Database using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to connect Azure Functions to Azure SQL Database by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-azure-sql-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-azure-sql-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Follow the [Azure SQL Database create quickstart](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart) to create a serverless Azure SQL Database.  The database can be empty or created from the sample dataset AdventureWorksLT.

1. Provide the following information at the prompts:

    |Prompt| Selection|
    |--|--|
    |**Resource group**|Choose the resource group where you created your function app in the [previous article](<../how_to_create_function_vs_code/_index.md>). |
    |**Database name**|Enter `mySampleDatabase`.|
    |**Server name**|Enter a unique name for your server. We can't provide an exact server name to use because server names must be globally unique for all servers in Azure, not just unique within a subscription. |
    |**Authentication method**|Select **SQL Server authentication**.|
    |**Server admin login**|Enter `azureuser`.|
    |**Password**|Enter a password that meets the complexity requirements.|
    |**Allow Azure services and resources to access this server**|Select **Yes**.|

    >**Important**
    >This article currently shows how to connect to Azure SQL Database by using SQL Server authentication. For the best security, you should instead use managed identities for the Azure SQL Database connection. For more information, see the [Create an Azure SQL Database server with a user-assigned managed identity](https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity-create-server).

1. Once the creation has completed, navigate to the database blade in the Azure portal, and, under **Settings**, select **Connection strings**. Copy the **ADO.NET** connection string for **SQL authentication**. Paste the connection string into a temporary document for later use.

    ![Screenshot of copying the Azure SQL Database connection string in the Azure portal.](<../../_media/adonet_connection_string_258124.png>)

1. Create a table to store the data from the HTTP request. In the Azure portal, navigate to the database blade and select **Query editor**. Enter the following query to create a table named `dbo.ToDo`:

    :::code language="sql" source="~/functions-sql-todo-sample/sql/create.sql" range="1-7":::

1. Verify that your Azure Function will be able to access the Azure SQL Database by checking the [server's firewall settings](https://learn.microsoft.com/en-us/azure/azure-sql/database/network-access-controls-overview#allow-azure-services). Navigate to the **server blade** on the Azure portal, and under **Security**, select **Networking**.  The exception for **Allow Azure services and resources to access this server** should be checked.

    ![Screenshot of checking the Azure SQL Database firewall settings in the Azure portal.](<../../_media/manage_server_firewall_7e77d5.png>)
