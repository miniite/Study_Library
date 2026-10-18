---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_sql_input/25_Connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure SQL input binding for Azure Functions - Connections

[← Usage](<24_Usage.md>) · [overview ↑](<_index.md>) · section 25/25 of [Azure SQL input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 25/25)** - Learn to use the Azure SQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `connectionStringSetting` property is set to a key in application settings that returns a value used by the Functions runtime to connect to the Azure SQL or SQL Server database used by the extension. The value of the connection property setting depends on the type of connection: 

+ **Managed identity connection**: The `connectionStringSetting` property returns a connection string that uses `Authentication=Active Directory Managed Identity` to authenticate without secrets. You can use either a system-assigned or user-assigned managed identity. For more information, see [Connect a function app to Azure SQL with managed identity](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-identity-access-azure-sql-with-managed-identity) and [Define identity connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections).
+ **[Key Vault reference](https://learn.microsoft.com/en-us/azure/key-vault/general/overview)**: The `connectionStringSetting` property setting returns an Azure Key Vault reference to the location where the connection string is centrally maintained. For more information, see [Define Key Vault connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections).
+ **[App Configuration reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-app-configuration/quickstart-azure-functions-csharp)**: The `connectionStringSetting` property setting returns an Azure App Configuration reference that returns a connection string or a Key Vault reference. For more information, see [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#azure-app-configuration) in the connections article. 
+ **Connection string**: The `connectionStringSetting` property setting returns the actual SQL connection string. Because the connection string may contain credentials, you should use a managed identity connection or at least store the connection string in Key Vault. For more information, see [Define connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections#define-connections).

To learn more about bindings connections, see [Manage connections in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/manage-connections).

The connection string is passed to [Microsoft.Data.SqlClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlclient.sqlconnection.connectionstring) and supports all keywords defined in the [SqlClient ConnectionString documentation](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlclient.sqlconnection.connectionstring?view=sqlclient-dotnet-core-5.0&preserve-view=true#Microsoft_Data_SqlClient_SqlConnection_ConnectionString). Notable keywords include:

- `Authentication`: Connect to Azure SQL with Microsoft Entra ID. Set to `Active Directory Managed Identity` for managed identities. For more information, see [Connect a function app to Azure SQL with managed identity](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-identity-access-azure-sql-with-managed-identity).
- `Command Timeout`: Wait for a specified amount of time in seconds before terminating a query (default 30 seconds).
- `ConnectRetryCount`: Automatically make additional reconnection attempts, especially applicable to Azure SQL Database serverless tier (default 1).
- `Pooling`: Reuse connections to the database to improve performance (default `true`). Additional settings for connection pooling include `Connection Lifetime`, `Max Pool Size`, and `Min Pool Size`. Learn more in the [ADO.NET documentation](https://learn.microsoft.com/en-us/sql/connect/ado-net/sql-server-connection-pooling).

## Next steps

- [Save data to a database (Output binding)](<../functions_bindings_azure_sql_output.md>)
- [Run a function when data is changed in a SQL table (Trigger)](<../functions_bindings_azure_sql_trigger/_index.md>)
- [Run a function from an HTTP request (trigger)](<../functions_bindings_http_webhook_trigger/_index.md>)
- [Review ToDo API sample with Azure SQL bindings](https://learn.microsoft.com/en-us/samples/azure-samples/azure-sql-binding-func-dotnet-todo/todo-backend-dotnet-azure-sql-bindings-azure-functions/)
