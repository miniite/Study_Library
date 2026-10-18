---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_sql_trigger"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure SQL trigger for Functions

**Learn page, split into 11 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the Azure SQL trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure SQL trigger uses [SQL change tracking](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-tracking-sql-server) functionality to monitor a SQL table for changes and trigger a function when a row is created, updated, or deleted. For configuration details for change tracking for use with the Azure SQL trigger, see [Set up change tracking](#set-up-change-tracking-required). For information on setup details of the Azure SQL extension for Azure Functions, see the [SQL binding overview](<../functions_bindings_azure_sql/_index.md>).

The Azure SQL trigger scaling decisions for the [Consumption and Premium plans](<../../01_Overview_and_Resources/functions_scale/_index.md>) are done via target-based scaling. For more information, see [Target-based scaling](<../functions_target_based_scaling/_index.md>) and review the [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>). 

> **Note**
> Support for Consumption plans requires [release v3.1.284 or later](https://github.com/Azure/azure-functions-sql-extension/releases) of the [Azure SQL bindings for Azure Functions](<../functions_bindings_azure_sql/_index.md>).
>

## Sections (read in order)

1. [Functionality Overview](<01_Functionality_Overview.md>)
2. [Example usage](<02_Example_usage.md>)
3. [Attributes](<03_Attributes.md>)
4. [Annotations](<04_Annotations.md>)
5. [Configuration](<05_Configuration.md>)
6. [Optional Configuration](<06_Optional_Configuration.md>)
7. [Set up change tracking (required)](<07_Set_up_change_tracking_required.md>)
8. [Grant permissions for Azure SQL trigger](<08_Grant_permissions_for_Azure_SQL_tr.md>)
9. [Enable runtime-driven scaling](<09_Enable_runtime_driven_scaling.md>)
10. [Retry support](<10_Retry_support.md>)
11. [Connections](<11_Connections.md>)
