---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/02_Data_access_and_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Data access and storage

[← Language and API support](<01_Language_and_API_support.md>) · [Streaming limitations →](<03_Streaming_limitations.md>) · section 2/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- You must use Unity Catalog to connect to external data sources. Use [external locations](<../../06_Data_guides/cloud_storage/_index.md>) to access cloud storage.
- Access to DBFS is limited. Use Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>) or [workspace files](<../../06_Data_guides/files_9adc0c/_index.md>) instead.
- The working directory for notebooks and job tasks is not guaranteed, so relative file paths and relative Python imports can fail. Use absolute paths to reference files, and import shared Python code as workspace files instead of relative modules. See [Work with Python and R modules](<../../06_Data_guides/workspace_modules.md>).
- Maven coordinates are not supported.
- Global temp views are not supported. When cross-session data passing is required, Databricks recommends using [session temporary views](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-view) or creating tables.

## User-defined functions (UDFs)

- User-defined functions (UDFs) cannot access the internet. Because of this, the [CREATE FUNCTION (External)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-function) command is not supported. Databricks recommends using [CREATE FUNCTION (SQL and Python)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-sql-function) to create UDFs.
- User-defined custom code, such as UDFs, `map`, and `mapPartitions`, cannot exceed 1 GB in memory usage.
- Scala UDFs cannot be used inside [higher-order functions](<../../06_Data_guides/higher_order_functions.md>).

## UI and logging

- The Spark UI is not available. Instead, use the query profile to view information about your Spark queries. See [Query profile](<../../09_Data_warehousing/query_profile/_index.md>).
- Spark logs are not available. Users only have access to client-side application logs.

## Networking and workspace access

- Cross-workspace access is allowed only if the workspaces are in the same region and the destination workspace does not have an IP ACL or front-end PrivateLink configured.
- [Databricks Container Services](<../custom_containers/_index.md>) is not supported.
- Serverless compute can't connect to resources that are reachable only over IPv6. Resources must be reachable over IPv4.
