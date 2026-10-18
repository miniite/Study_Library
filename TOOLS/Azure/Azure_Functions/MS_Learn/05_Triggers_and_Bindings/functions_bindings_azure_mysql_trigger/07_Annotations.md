---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_trigger/07_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL trigger binding for Azure Functions - Annotations

[← Example usage](<06_Example_usage.md>) · [Configuration →](<08_Configuration.md>) · section 7/12 of [Azure Database for MySQL trigger binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Learn how to use the Azure Database for MySQL trigger binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the `@MySQLTrigger` annotation on parameters whose values would come from Azure Database for MySQL. This annotation supports the following elements:

| Element |Description|
|---------|---------|
| `name` | Required. The name of the parameter that the trigger binds to. |
| `tableName` | Required. The name of the table that the trigger monitors.  |
| `connectionStringSetting` | Required. The name of an app setting that contains the connection string for the database that contains the table monitored for changes. The name of the connection string setting corresponds to the application setting (in local.settings.json for local development) that contains the [connection string](https://dev.mysql.com/doc/connector-net/en/connector-net-connections-string.html) to Azure Database for MySQL.|
| `LeasesTableName` | Optional. The name of the table for storing leases. If it's not specified, the name is `Leases_{FunctionId}_{TableId}`.|
