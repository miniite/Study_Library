---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview of Azure Database for MySQL bindings for Azure Functions

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to use Azure Database for MySQL bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This set of articles explains how to work with [Azure Database for MySQL](https://learn.microsoft.com/en-us/azure/mysql/index) bindings in Azure Functions. Azure Functions supports input bindings, output bindings and trigger bindings in general availability for Azure Database for MySQL

| Action | Type |
|---------|---------|
| Read data from a database | [Input binding](<functions_bindings_azure_mysql_input/_index.md>) |
| Save data to a database |[Output binding](<functions_bindings_azure_mysql_output/_index.md>) |
| Trigger a function when a change is detected in a MySQL table | [Trigger binding](<functions_bindings_azure_mysql_trigger/_index.md>) |

## Install the extension

The extension NuGet package that you install depends on the C# mode you're using in your function app:

**Isolated worker model**

Functions run in an isolated C# worker process. To learn more, see [Guide for running C# Azure functions in an isolated worker process](<../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

Add the extension to your project by installing [this NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.MySql/1.0.129/).

```bash
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.MySql --version 1.0.129
```

**In-process model**

Functions run in the same process as the Azure Functions host. To learn more, see [Develop C# class library functions using Azure Functions](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

Add the extension to your project by installing [this NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.MySql/1.0.129).

```bash
dotnet add package Microsoft.Azure.WebJobs.Extensions.MySql --version 1.0.129
```

---

## Install the bundle

The extension for Azure Database for MySQL bindings is part of the v4 [extension bundle](<extension_bundles/_index.md>). This bundle is specified in your host.json project file.

### Bundle v4.x

You can use the extension bundle by adding or replacing the following code in your host.json file:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 5.0.0)"
  }
}
```

---

## Install the bundle

The extension for Azure Database for MySQL bindings is part of the v4 [extension bundle](<extension_bundles/_index.md>). This bundle is specified in your host.json project file.

### Bundle v4.x

You can use the extension bundle by adding or replacing the following code in your host.json file:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 5.0.0)"
  }
}
```

---

## Install the bundle

The extension for Azure Database for MySQL bindings is part of the v4 [extension bundle](<extension_bundles/_index.md>). This bundle is specified in your host.json project file.

### Bundle v4.x

You can use the extension bundle by adding or replacing the following code in your host.json file:

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 5.0.0)"
  }
}
```

---

## Update packages

You can use the extension bundle with an update to the pom.xml file in your Java Azure Functions project, as shown in the following snippet:

```xml
<dependency>
<groupId>com.microsoft.azure.functions</groupId>
<artifactId>azure-functions-java-library-mysql</artifactId>
<version>1.0.2</version>
</dependency>
```

## MySQL connection string

Azure Database for MySQL bindings for Azure Functions have a required property for the connection string. These bindings pass the connection string to the MySql.Data.MySqlClient library and provide support as defined in the [MySqlClient ConnectionString documentation](https://dev.mysql.com/doc/connector-net/en/connector-net-connections-string.html). Notable keywords include:

- `server`: The host on which the server instance is running. The value can be a host name, IPv4 address, or IPv6 address.
- `uid`: The MySQL user account to provide for the authentication process.
- `pwd`: The password to use for the authentication process.
- `database`: The default database for the connection. If no database is specified, the connection has no default database.

## Considerations

- Azure Database for MySQL bindings support version 4.x and later of the Azure Functions runtime.
- You can find source code for the Azure Database for MySQL bindings in [this GitHub repository](https://github.com/Azure/azure-functions-mysql-extension/tree/main/src).
- These bindings require connectivity to Azure Database for MySQL.
- Output bindings against tables with columns of spatial data types `GEOMETRY`, `POINT`, and `POLYGON` aren't supported. Data upserts fail.

## Samples

In addition to the samples for C#, Java, JavaScript, PowerShell, and Python available in the [GitHub repository for Azure Database for MySQL bindings](https://github.com/Azure/azure-functions-mysql-extension/tree/main/samples), more are available in [Azure Samples](https://github.com/Azure-Samples).

## Related content

- [Read data from a database (input binding)](<functions_bindings_azure_mysql_input/_index.md>)
- [Save data to a database (output binding)](<functions_bindings_azure_mysql_output/_index.md>)
- [Trigger a function when a change is detected in a table (trigger binding)](<functions_bindings_azure_mysql_trigger/_index.md>)
