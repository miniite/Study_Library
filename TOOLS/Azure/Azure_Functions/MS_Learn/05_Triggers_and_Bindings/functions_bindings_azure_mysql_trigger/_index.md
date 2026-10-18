---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_mysql_trigger"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Database for MySQL trigger binding for Azure Functions

**Learn page, split into 12 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure Database for MySQL trigger binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-mysql-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Database for MySQL trigger bindings monitor the user table for changes (inserts and updates) and invoke the function with updated row data.

Azure Database for MySQL trigger bindings use `az_func_updated_at` and column data to monitor the user table for changes. As such, you need to alter the table structure to allow change tracking on the MySQL table before you use the trigger support. You can enable the change tracking on a table through the following query. For example, enable it on the `Products` table:

```sql
ALTER TABLE Products
ADD az_func_updated_at TIMESTAMP DEFAULT 
CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;
```

The table for leases contains all columns that correspond to the primary key from the user table and three more columns: `az_func_AttemptCount`, `az_func_LeaseExpirationTime`, and `az_func_SyncCompletedTime`. If any of the primary key columns have the same name, the result is an error message that lists conflicts. In this case, the listed primary key columns must be renamed for the trigger to work.

## Sections (read in order)

1. [Functionality overview](<01_Functionality_overview.md>)
2. [Example usage](<02_Example_usage.md>)
3. [Example usage](<03_Example_usage.md>)
4. [Example usage](<04_Example_usage.md>)
5. [Example usage](<05_Example_usage.md>)
6. [Example usage](<06_Example_usage.md>)
7. [Annotations](<07_Annotations.md>)
8. [Configuration](<08_Configuration.md>)
9. [Optional configuration](<09_Optional_configuration.md>)
10. [Set up change tracking (required)](<10_Set_up_change_tracking_required.md>)
11. [Enable runtime-driven scaling](<11_Enable_runtime_driven_scaling.md>)
12. [Retry support](<12_Retry_support.md>)
