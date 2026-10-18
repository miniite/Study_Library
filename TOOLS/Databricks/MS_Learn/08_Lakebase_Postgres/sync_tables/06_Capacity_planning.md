---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/sync_tables/06_Capacity_planning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve lakehouse data with synced tables - Capacity planning

[← Data types and compatibility](<05_Data_types_and_compatibility.md>) · [Ownership and permissions →](<07_Ownership_and_permissions.md>) · section 6/8 of [Serve lakehouse data with synced tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Serve lakehouse data through Lakebase for operational analytics and real-time applications
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/sync-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When planning your synced tables implementation, consider these resource requirements:

- **Connection usage**: Each synced table uses up to 16 connections to your Lakebase database, which count toward the project's connection limit.
- **Size quota**: Total logical data across all synced tables counts toward the branch's [database storage quota](<../manage_projects.md#storage-quota>). Contact Databricks Support if you need a larger quota. Individual tables don't have a quota, but Databricks recommends not exceeding 1 TB for tables requiring refreshes.
- **Full-refresh size**: When triggering a full-refresh, the old version in Postgres is not deleted until the new sync completes. Both versions temporarily count toward the logical database size quota during the refresh.
- **Tables per source**: A single source table can have up to 20 synced tables.
- **Naming requirements**: Database, schema, and table names may only contain alphanumeric characters and underscores (`[A-Za-z0-9_]+`).
- **Source identifier guidance**: Avoid using uppercase letters or special characters in column or table names in the source Unity Catalog table. If you keep them, you must quote those identifiers when referencing them in Postgres.
- **Schema evolution**: Only additive schema changes (like adding columns) are supported for Triggered and Continuous modes.
- **Changing the table definition**: Updating a synced table's definition in place isn't supported through any interface (UI, SDKs, CLI, REST API, Terraform, or DABs). To change the primary key or timeseries key, or to make a non-additive schema change, delete the synced table and create a new one.
- **Duplicate keys**: If two rows have the same primary key in the source table, the sync pipeline fails unless you configure deduplication using a [timeseries key](#create-a-synced-table).
- **API idempotency**: Synced table APIs are idempotent, so retry on transient errors to ensure timely operations.
- **Update rate**: For Lakebase the sync pipeline supports Continuous and Triggered writes at approximately 150 rows per second per Capacity Unit (CU) and Snapshot writes at up to 2,000 rows per second per CU.

## Operations allowed on synced tables in Postgres

Azure Databricks recommends performing only the following operations in Postgres for synced tables to prevent accidental overwrites or data inconsistencies:

- Read-only queries
- Creating indexes
- Dropping the table (to free up space after removing the synced table from Unity Catalog)

While it's possible to modify synced tables in Postgres in other ways, it interferes with the synchronization pipeline.
