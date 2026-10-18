---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_output/08_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL output binding for Azure Functions - Attributes

[← Examples - HTTP trigger, write records to a table](<07_Examples_HTTP_trigger_write_record.md>) · [Configuration →](<09_Configuration.md>) · section 8/10 of [Azure Database for MySQL output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how to use the Azure Database for MySQL output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [C# library](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) uses the `MySqlAttribute` attribute to declare the MySQL bindings on the function, which has the following properties:

| Attribute property |Description|
|---------|---------|
| `CommandText` | Required. The name of the table that the binding writes to.  |
| `ConnectionStringSetting` | Required. The name of an app setting that contains the connection string for the database to which data is written. This value isn't the actual connection string and must instead resolve to an environment variable. |

## Annotations

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the `@MySQLOutput` annotation on parameters whose value would come from Azure Database for MySQL. This annotation supports the following elements:

| Element |Description|
|---------|---------|
| `commandText` | Required. The name of the table that the binding writes to.  |
| `connectionStringSetting` | Required. The name of an app setting that contains the connection string for the database to which data is written. This value isn't the actual connection string and must instead resolve to an environment variable.|
| `name` |  Required. The unique name of the function binding. |
