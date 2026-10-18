---
id: "TOOLS/Databricks/MS_Learn/21_Tables/automatic_upgrades/01_How_automatic_upgrades_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic upgrades - How automatic upgrades work

[← overview](<_index.md>) · [Supported features →](<02_Supported_features.md>) · section 1/5 of [Automatic upgrades](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Automatic upgrades enable recommended features on Unity Catalog managed Delta Lake and Apache Iceberg tables without code changes or manual `ALTER TABLE` statements, after verifying workload compatibility over an observation window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic upgrades monitor Unity Catalog managed table access patterns and use an observation window to verify that access patterns are compatible before turning on any feature. The observation window is 50 days for upgrades in Public Preview, and 100 days for upgrades that are generally available. See [Supported features](#supported-features).

Automatic upgrades use serverless compute to upgrade tables in the background. There is no charge for this process.

### Schemas and tables

The behavior of automatic upgrades depends on whether a schema is new or already existed when the feature was released. When you create a new table, it inherits features from its schema's default properties. The following table describes each case:

| Schema | Table | Behavior |
| --- | --- | --- |
| New | New | Automatic upgrades set schema-level defaults at creation time so that tables immediately inherit all supported features. |
| Existing | New | Automatic upgrades turn on a feature only if all tables in its schema were accessed by verified workloads during the prior observation window. Otherwise, if a single unverified workload accessed any table in the schema, automatic upgrades ignore the new table. See [verified workloads](#verified-workloads). |
| Existing | Existing | Automatic upgrades turn on a feature when all of the following are true:   - Only verified workloads have accessed the table within the observation window. See [verified workloads](#verified-workloads). - The table's first recorded access occurred before the observation window. - The table was accessed within the last 30 days. Automatic upgrades skip inactive tables. |

### Verified workloads

A workload is considered verified for a specific feature if it accessed the table from a Databricks cluster with a Databricks Runtime version at or above the feature's minimum required version.

Automatic upgrades consider the following workloads unverified:

- External clients and third-party services such as Flink or Presto. See [Unity Catalog integrations](<../../06_Data_guides/integrations.md>).
- Azure Databricks services with direct table access, such as Zerobus, that bypass standard Databricks Runtime access patterns. See [Zerobus Ingest overview](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-overview).

If any table in a schema was accessed within the observation window by a Databricks Runtime version below the feature's minimum required version or by an external client, automatic upgrades don't turn on the corresponding feature on any table in that schema.
