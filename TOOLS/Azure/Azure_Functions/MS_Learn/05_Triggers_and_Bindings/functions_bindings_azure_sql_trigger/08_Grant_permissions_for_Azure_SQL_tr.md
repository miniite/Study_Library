---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_azure_sql_trigger/08_Grant_permissions_for_Azure_SQL_tr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure SQL trigger for Functions - Grant permissions for Azure SQL trigger

[← Set up change tracking (required)](<07_Set_up_change_tracking_required.md>) · [Enable runtime-driven scaling →](<09_Enable_runtime_driven_scaling.md>) · section 8/11 of [Azure SQL trigger for Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn to use the Azure SQL trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using the Azure SQL trigger with Azure Functions (including when using [managed identity](<../../03_Tutorials/functions_identity_access_azure_sql_with_mana.md>)), the database principal must be granted additional permissions beyond those required for input and output bindings.

The `db_datareader` and `db_datawriter` roles used for input and output bindings aren't  sufficient for SQL triggers.

The Azure SQL trigger relies on [SQL change tracking](#set-up-change-tracking-required) to detect changes and uses internal state tables in an `az_func` schema. To function correctly, the following permissions are required:

1. Grant the identity permissions to create the schema and tables used internally by the trigger:

    ```sql
    GRANT CREATE TABLE TO [<UserOrManagedIdentity>];
    GRANT CREATE SCHEMA TO [<UserOrManagedIdentity>];
    ```

1. Grant read access and change tracking on the monitored table:

    ```sql
    GRANT SELECT ON [<TableName>] TO [<UserOrManagedIdentity>];
    GRANT VIEW CHANGE TRACKING ON [<TableName>] TO [<UserOrManagedIdentity>];
    ```

1. Create the `az_func` schema used internally by the trigger and grant permissions on it:

    ```sql
    CREATE SCHEMA az_func;
    GO
    GRANT ALTER ON SCHEMA::az_func TO [<UserOrManagedIdentity>];
    GRANT SELECT, INSERT, UPDATE, DELETE ON SCHEMA::az_func TO [<UserOrManagedIdentity>];
    ```
