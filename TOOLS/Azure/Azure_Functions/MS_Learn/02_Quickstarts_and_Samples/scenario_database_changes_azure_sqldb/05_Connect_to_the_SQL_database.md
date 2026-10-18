---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb/05_Connect_to_the_SQL_database"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to Azure SQL Database changes using Azure Functions - Connect to the SQL database

[← Review the code (optional)](<04_Review_the_code_optional.md>) · [Run the function locally →](<06_Run_the_function_locally.md>) · section 5/7 of [Quickstart: Respond to Azure SQL Database changes using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure SQL Database trigger function that runs in response to changes in a SQL table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the SQL Server (mssql) extension for Visual Studio Code to connect to the new database. This extension helps you make updates in the `ToDo` table to run the SQL trigger function.

1. Press <kbd>F1</kbd> and in the command palette search for and run the command `MS SQL: Add Connection`.

1. In the **Connection dialog**, change **Input type** to **Browse Azure** and then set these remaining options:

    | Option | Choose | Description |
    | ---- | ---- | --- |
    | **Server** | Your SQL Server instance | By default, all servers accessible to your Azure account are displayed. Use **Subscription**, **Resource group**, and **Location** to help filter the servers list.  |
    | **Database** | `ToDo` | The database created during the provisioning process. |
    | **Authentication type** | **Microsoft Entra ID** | If you aren't already signed-in, select **Sign in** and sign in to your Azure account. |
    | **Tenant ID** | The specific account tenant. | If your account has more than one tenant, choose the correct tenant for your subscription. |

1. Select **Connect** to connect to your database. The connection uses your local user account, which is granted admin permissions in the hosting server and mapped to `dbo` in the database.

1. In the **SQL Server** view, locate and expand **Connections** and then your new server in SQL Server explorer. Expand **Tables** and verify that the `ToDo` table exists. If it doesn't exist, you might need run `azd provision` again and check for errors.
