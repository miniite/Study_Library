---
id: "TOOLS/Databricks/MS_Learn/25_Administration/mlflow/03_Sharing_access_with_users"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow system tables reference - Sharing access with users

[← Table schemas](<02_Table_schemas.md>) · [Example use cases of MLflow metadata →](<04_Example_use_cases_of_MLflow_metada.md>) · section 3/4 of [MLflow system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn to use the MLflow system tables to query experiment run metadata in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, only account admins have access to system schemas. To give additional users access to the tables, an account admin must grant them the USE and SELECT permissions on the `system.mlflow.` schema. See [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

**Any user who has access to these tables can view metadata across all MLflow experiments for all workspaces in the account**. To configure table access for a given group rather than individual users, see [Unity Catalog best practices](<../../27_Unity_Catalog/best_practices_4be761/_index.md>).

If you require finer-grained control than granting all users access to the table, you can use [dynamic views](<../../06_Data_guides/dynamic.md>) with custom criteria to grant groups certain access. For example, you could create a view that only shows records from a particular set of experiment IDs. After configuring a custom view, give the name of the view to your users so that they can query the dynamic view rather than the system table directly.

Note

You cannot directly sync [MLflow experiment permissions](<../../15_Machine_learning/experiments/_index.md>) with [Unity Catalog permissions](<../../27_Unity_Catalog/access_control.md>).
