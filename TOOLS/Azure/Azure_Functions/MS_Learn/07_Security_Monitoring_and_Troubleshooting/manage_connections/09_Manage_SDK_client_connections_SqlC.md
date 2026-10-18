---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/09_Manage_SDK_client_connections_SqlC"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Manage SDK client connections - SqlClient connections

[← Manage SDK client connections - Client code examples](<08_Manage_SDK_client_connections_Clie.md>) · [Azure App Configuration →](<10_Azure_App_Configuration.md>) · section 9/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your function code can use the .NET Framework Data Provider for SQL Server ([SqlClient](https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient)) to make connections to a SQL relational database. This provider is also the underlying provider for data frameworks that rely on ADO.NET, such as [Entity Framework](https://learn.microsoft.com/en-us/ef/ef6/). Unlike [HttpClient](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpclient) and [DocumentClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.documents.client.documentclient) connections, ADO.NET implements connection pooling by default. But because you can still run out of connections, you should optimize connections to the database. For more information, see [SQL Server Connection Pooling (ADO.NET)](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-connection-pooling).

> **Tip**
> Some data frameworks, such as Entity Framework, typically get connection strings from the **ConnectionStrings** section of a configuration file. In this case, you must explicitly add SQL database connection strings to the **Connection strings** collection of your function app settings and in the [local.settings.json file](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) in your local project. If you're creating an instance of [SqlConnection](https://learn.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnection) in your function code, store the connection string value in **Application settings** with your other connections.
