---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_input/22_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL input binding for Azure Functions - Configuration

[← Annotations](<21_Annotations.md>) · [Configuration →](<23_Configuration.md>) · section 22/23 of [Azure Database for MySQL input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/23)** - Learn how to use the Azure Database for MySQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Model v4**

The following table explains the properties that you can set on the `options` object passed to the `input.generic()` method:

| Property | Description |
|---------|----------------------|
| `commandText` | Required. The MySQL query command or name of the stored procedure that the binding executes.  |
| `connectionStringSetting` | Required. The name of an app setting that contains the connection string for the database against which the query or stored procedure is executed. This value isn't the actual connection string and must instead resolve to an environment variable name. Optional keywords in the connection string value are [available to refine MySQL bindings connectivity](<../functions_bindings_azure_mysql.md#mysql-connection-string>). |
| `commandType` | Required. A [`CommandType`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype) value, which is [`Text`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype#fields) for a query and [`StoredProcedure`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype#fields) for a stored procedure. |
| `parameters` | Optional. Zero or more parameter values passed to the command during execution as a single string. Must follow the format `@param1=param1,@param2=param2`. The parameter name and parameter value can't contain a comma (`,`) or an equal sign (`=`). |

**Model v3**

The following table explains the binding configuration properties that you set in the function.json file:

| Property | Description |
|---------|----------------------|
|`type` |  Required. Must be set to `Mysql`. |
|`direction` | Required. Must be set to `in`. |
|`name` |  Required. The name of the variable that represents the query results in function code. |
| `commandText` | Required. The MySQL query command or name of the stored procedure that the binding executes.  |
| `connectionStringSetting` | Required. The name of an app setting that contains the connection string for the database against which the query or stored procedure is executed. This value isn't the actual connection string and must instead resolve to an environment variable name. Optional keywords in the connection string value are [available to refine MySQL bindings connectivity](<../functions_bindings_azure_mysql.md#mysql-connection-string>). |
| `commandType` | Required. A [`CommandType`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype) value, which is [`Text`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype#fields) for a query and [`StoredProcedure`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype#fields) for a stored procedure. |
| `parameters` | Optional. Zero or more parameter values passed to the command during execution as a single string. Must follow the format `@param1=param1,@param2=param2`. The parameter name and parameter value can't contain a comma (`,`) or an equal sign (`=`). |

---
