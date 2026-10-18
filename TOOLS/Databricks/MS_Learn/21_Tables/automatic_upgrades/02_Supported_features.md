---
id: "TOOLS/Databricks/MS_Learn/21_Tables/automatic_upgrades/02_Supported_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic upgrades - Supported features

[← How automatic upgrades work](<01_How_automatic_upgrades_work.md>) · [Observe enabled features →](<03_Observe_enabled_features.md>) · section 2/5 of [Automatic upgrades](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Automatic upgrades enable recommended features on Unity Catalog managed Delta Lake and Apache Iceberg tables without code changes or manual `ALTER TABLE` statements, after verifying workload compatibility over an observation window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic upgrades apply to a subset of generally available features, described in the following tables. Feature availability might differ by region.

Important

Automatic liquid clustering applies only to new tables. Unlike the other features, it is added by default when you create a table and never applies to existing tables.

### Features with upgrades that are generally available

The following features are generally available, and automatic upgrades apply them to the specified table types. The automatic upgrade system is also generally available.

Each feature rolls out gradually, starting on its release date and reaching all customers within about six months.

| Feature | Table types | Minimum compatible Databricks Runtime version | What it does | Release date |
| --- | --- | --- | --- | --- |
| [Automatic liquid clustering](<../clustering/_index.md>) | - All new tables | 15.4 LTS | Automatically organizes table data based on frequently queried columns to improve query performance without manual partitioning. Automatic upgrades don't apply this feature to existing tables. | May 22, 2026 |
| [Checkpoint V2](<../checkpoint_v2.md>) | - All new tables - Existing tables | 13.3 LTS | Supports more concurrent writers and reduces write conflicts on large or frequently updated tables. | May 19, 2026 for new tables in new schemas July 13, 2026 for all tables in existing schemas |
| [Row tracking](<../row_tracking.md>) | - All new tables - Existing tables | 14.0 | Maintains hidden row IDs for incremental processing. When row tracking is enabled, [automatic change data feed](<../change_data_feed/_index.md>) is available without additional configuration. See [AUTO CDC APIs](<../../07_Data_Engineering/cdc/_index.md>). | July 25, 2026 for new tables in new schemas July 13, 2026 for all tables in existing schemas |
| [Catalog commits](<../catalog_commits.md>) | - New tables in new schemas | 16.4 LTS | Centralizes commits in Unity Catalog to allow multi-table transactions, improve interoperability for external writes, and allow governance policies across engines. | July 13, 2026 |
| [Parquet v2](<../parquet_v2.md>) | - New tables in new schemas | 18.1 | Uses advanced Parquet encodings, data page headers, and `INT64` timestamps to improve query performance and reduce storage on Delta Lake tables. | June 25, 2026 |

### Features with upgrades in Public Preview

The following features are generally available, but their automatic upgrades are in Public Preview and require enrollment.

Important

Automatic upgrades for the following features are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To enroll, complete [this form](https://forms.gle/vNvALkzroJwNnUnc6) with your account ID. No code changes or additional configuration are required after enrollment.

Automatic upgrades apply to these features only if you are enrolled in the Public Preview, and they take effect immediately after you enroll:

| Feature | Table types | Minimum compatible Databricks Runtime version | What it does |
| --- | --- | --- | --- |
| [Catalog commits](<../catalog_commits.md>) | - All tables in existing schemas | 16.4 LTS | Centralizes commits in Unity Catalog to allow multi-table transactions, improve interoperability for external writes, and allow governance policies across engines. |
| [Column mapping](<../column_mapping.md>) | - All tables | 15.4 LTS | Enables you to rename and drop columns without rewriting data. |
| [Parquet v2](<../parquet_v2.md>) | - All tables in existing schemas | 18.1 | Uses advanced Parquet encodings, data page headers, and `INT64` timestamps to improve query performance and reduce storage on Delta Lake tables. |

## Requirements

- Serverless compute must be available in your region.
- Tables must be Unity Catalog managed tables in Delta Lake or Apache Iceberg formats.
