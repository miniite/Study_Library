---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/register_uc/01_Why_register_in_Unity_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Register a Lakebase database in Unity Catalog - Why register in Unity Catalog

[← overview](<_index.md>) · [Register a database →](<02_Register_a_database.md>) · section 1/5 of [Register a Lakebase database in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Register your Lakebase database in Unity Catalog to enable unified governance and cross-source queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/register-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Registration has several benefits:

*Unified governance*: Apply Unity Catalog's governance controls—permissions, lineage tracking, and audit logs—to your Lakebase data alongside your lakehouse data.

*Cross-source queries*: Query both Unity Catalog tables and Lakebase databases from a single SQL interface, enabling analytics that combine transactional and analytical data.

*Centralized discovery*: Find and discover Lakebase databases, schemas, and tables through Catalog Explorer alongside other data sources in your workspace.

*Integrated workflows*: Use Lakebase data in Azure Databricks dashboards and applications without switching contexts or managing separate connections.

## How it works

Registration creates a read-only Unity Catalog catalog that mirrors your Postgres database structure, providing metadata access to your database objects (schemas, tables, views) through Unity Catalog's governance layer.

You initiate registration from Catalog Explorer rather than from the Lakebase interface, which integrates naturally with Unity Catalog's catalog creation workflow.

After registration:

- Your Lakebase database appears as a catalog in Unity Catalog
- Unity Catalog permissions control who can view and query the database
- The catalog remains read-only—you manage the actual database through Lakebase

## Prerequisites

- An existing Lakebase project with at least one database
- `CREATE CATALOG` privileges on the Unity Catalog metastore
- Serverless compute to query the registered catalog: a serverless SQL warehouse or [serverless compute for notebooks and jobs](<../../18_Compute/serverless.md>). Pro and classic SQL warehouses and classic compute aren't supported.

Important

Lakebase catalogs in Unity Catalog require serverless compute, both to run queries and to browse the catalog in Catalog Explorer. Using a Pro or classic SQL warehouse or classic compute returns a `PERMISSION_DENIED` error (`UC_LAKEBASE_CATALOG_ACCESS_DENIED`). To fix it, switch to a serverless SQL warehouse in the SQL editor, or attach your notebook or job to serverless compute.
