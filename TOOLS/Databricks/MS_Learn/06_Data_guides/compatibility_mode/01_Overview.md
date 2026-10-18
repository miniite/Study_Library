---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/compatibility_mode/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compatibility Mode - Overview

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/6 of [Compatibility Mode](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use Compatibility Mode to read Unity Catalog managed tables, streaming tables, and materialized views from external Delta and Iceberg clients while maintaining optimal performance on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode](https://learn.microsoft.com/en-us/azure/databricks/external-access/compatibility-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When enabled on a managed table, streaming table, or materialized view, Compatibility Mode generates a read-only version of your table at a chosen location. This compatibility version includes v1 metadata for both Delta Lake and Iceberg formats, providing the following capabilities:

- **Interoperability with any Delta Lake client**: Read your managed tables, including streaming tables or materialized views, from clients like Amazon Athena, Snowflake, and Amazon Redshift directly from storage or through the Unity REST API
- **Interoperability with any Iceberg client**: Read your managed tables, including streaming tables or materialized views, from Iceberg clients like Apache Spark, Apache Trino, and Snowflake through the Iceberg REST catalog
- **Set-and-forget automation**: Automate data and metadata refreshes for compatibility versions, with the ability to configure refresh intervals to near real-time
