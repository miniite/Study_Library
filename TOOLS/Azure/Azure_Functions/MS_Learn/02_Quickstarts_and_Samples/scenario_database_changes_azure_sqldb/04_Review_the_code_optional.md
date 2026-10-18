---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb/04_Review_the_code_optional"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to Azure SQL Database changes using Azure Functions - Review the code (optional)

[← Create Azure resources](<03_Create_Azure_resources.md>) · [Connect to the SQL database →](<05_Connect_to_the_SQL_database.md>) · section 4/7 of [Quickstart: Respond to Azure SQL Database changes using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure SQL Database trigger function that runs in response to changes in a SQL table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-sqldb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The sample defines two functions:

| Function name | Code file | Trigger type | Description |
| ---- | ---- | ---- |
| `httptrigger-sql-output` | [sql_output_http_trigger.cs](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/blob/main/sql_output_http_trigger.cs) | HTTP trigger | Accepts a properly formatted JSON payload and uses the SQL output binding to insert the object as a row in the `ToDo` table. |
|  `ToDoTrigger`| [sql_trigger.cs](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/blob/main/sql_trigger.cs)  | SQL trigger | Listens on the `ToDo` table for row-level changes and returns an object that represents the changed row. |

The `ToDoItem` type is defined in [ToDoItem.cs](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql/blob/main/ToDoItem.cs).

| Function name | Code file | Trigger type | Description |
| ---- | ---- | ---- |
| `http_trigger_sql_output` | [function_app.py](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/blob/main/function_app.py#L46C5-L46C28) | HTTP trigger | Accepts a properly formatted JSON payload and uses the SQL output binding to insert the object as a row in the `ToDo` table. |
| `httptrigger-sql-output` | [sql_trigger_todo](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/blob/main/function_app.py#L15C5-L15C21) | SQL trigger | Listens on the `ToDo` table for row-level changes and returns an object that represents the changed row. |

The `ToDoItem` type is defined in [todo_item.py](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql/blob/main/todo_item.py).

| Function name | Code file | Trigger type | Description |
| ---- | ---- | ---- |
| `httpTriggerSqlOutput` | [sql_output_http_trigger.ts](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/blob/main/src/functions/sql_output_http_trigger.ts) | HTTP trigger | Accepts a properly formatted JSON payload and uses the SQL output binding to insert the object as a row in the `ToDo` table. |
| `sqlTriggerToDo` | [sql_trigger.ts](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/blob/main/src/functions/sql_trigger.ts) | SQL trigger | Listens on the `ToDo` table for row-level changes and returns an object that represents the changed row. |

The `ToDoItem` type is defined in [ToDoItem.ts](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql/blob/main/src/models/ToDoItem.ts).

Both functions use the app-level `AZURE_SQL_CONNECTION_STRING_KEY_*` environment variables that define an identity-based connection to the Azure SQL Database instance using Microsoft Entra ID authentication. These environment variables are created for you both in Azure (function app settings) and locally (local.settings.json) during the `azd provision` operation.
