---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_input/20_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL input binding for Azure Functions - Attributes

[← Examples - HTTP trigger, delete rows](<19_Examples_HTTP_trigger_delete_rows.md>) · [Annotations →](<21_Annotations.md>) · section 20/23 of [Azure Database for MySQL input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/23)** - Learn how to use the Azure Database for MySQL input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [C# library](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) uses the `MySqlAttribute` attribute to declare the MySQL bindings on the function. The attribute has the following properties:

| Attribute property |Description|
|---------|---------|
| `CommandText` | Required. The MySQL query command or name of the stored procedure that the binding executes.  |
| `ConnectionStringSetting` | Required. The name of an app setting that contains the connection string for the database against which the query or stored procedure is executed. This value isn't the actual connection string and must instead resolve to an environment variable name. |
| `CommandType` | Required. A [`CommandType`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype) value, which is [`Text`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype#fields) for a query and [`StoredProcedure`](https://learn.microsoft.com/en-us/dotnet/api/system.data.commandtype#fields) for a stored procedure. |
| `Parameters` | Optional. Zero or more parameter values passed to the command during execution as a single string. Must follow the format `@param1=param1,@param2=param2`. The parameter name and parameter value can't contain a comma (`,`) or an equal sign (`=`). |
