---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to Azure SQL Database changes using Azure Functions

**Learn page, split into 7 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure SQL Database trigger function that runs in response to changes in a SQL table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this Quickstart, you use Visual Studio Code to build an app that responds to changes in an Azure SQL Database table. After testing the code locally, you deploy it to a new serverless function app running in a Flex Consumption plan in Azure Functions.

The project source uses the Azure Developer CLI (azd) extension with Visual Studio Code to simplify initializing and verifying your project code locally, and deploying your code to Azure. This deployment follows current best practices for secure and scalable Azure Functions deployments.

> **Important**
> While responding to [changes in an Azure SQL database](<../../05_Triggers_and_Bindings/functions_bindings_azure_mysql_trigger/_index.md>) is supported for all languages, this quickstart scenario currently only has examples for C#, Python, and TypeScript. To complete this quickstart, select one of these supported languages at the top of the article.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Initialize the project](<02_Initialize_the_project.md>)
3. [Create Azure resources](<03_Create_Azure_resources.md>)
4. [Review the code (optional)](<04_Review_the_code_optional.md>)
5. [Connect to the SQL database](<05_Connect_to_the_SQL_database.md>)
6. [Run the function locally](<06_Run_the_function_locally.md>)
7. [Invoke the function on Azure](<07_Invoke_the_function_on_Azure.md>)
