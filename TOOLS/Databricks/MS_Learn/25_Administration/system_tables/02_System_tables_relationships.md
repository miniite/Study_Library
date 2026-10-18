---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables/02_System_tables_relationships"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System tables reference - System tables relationships

[← What are system tables? + Which system tables are available?](<01_What_are_system_tables_Which_syste.md>) · [Configure system table data retention →](<03_Configure_system_table_data_retent.md>) · section 2/5 of [System tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about Azure Databricks system tables for monitoring costs, auditing activity, tracking compute, and observing data and AI workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following entity-relationship diagram outlines how the currently available system tables relate to one another. This diagram highlights the primary and foreign keys of each table.

![Entity relationship diagram of the Databricks system tables](<../../_media/system_tables_erd_d005f5_343786.svg>)

## Enable system tables

Because system tables are governed by Unity Catalog, you need to have at least one Unity Catalog-enabled workspace in your account to enable your account's system tables. System tables include data from all workspaces in your account, but they can only be accessed from a Unity Catalog-enabled workspace.

The metastore needs to be on Unity Catalog Privilege Model Version 1.0 to access system tables. See [Upgrade to privilege inheritance](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/upgrade-privilege-model).

## Grant access to system tables

Access to system tables is governed by Unity Catalog. Users with both the account admin and metastore admin roles have access to system tables by default. To allow other users to query system tables, the admin must grant users the following permissions: `USE CATALOG` on the system catalog, `USE SCHEMA` on the system schemas, and `SELECT` on the system schemas. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

System tables are read-only and cannot be modified.

Note

If your account was created after November 9, 2023, you might not have a metastore admin by default. For more information, see [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

## Do system tables contain data for all workspaces in your account?

System tables contain operational data for all workspaces in your account deployed within the same cloud region. Some tables include global data. For details, see the [list of available tables](#tables).

Although system tables can only be accessed through a Unity Catalog workspace, they include operational data from non-Unity Catalog workspaces in your account.

## Where is system table data stored?

Your account's system table data is stored in a Azure Databricks-hosted storage account located in the same region as your metastore. The data is securely shared with you using OpenSharing.
