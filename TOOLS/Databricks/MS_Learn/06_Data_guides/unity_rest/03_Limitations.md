---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unity_rest/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Databricks tables from Delta clients - Limitations

[← Requirements](<02_Requirements.md>) · [Access Delta tables with Apache Spark using PAT authentication →](<04_Access_Delta_tables_with_Apache_Sp.md>) · section 3/5 of [Access Databricks tables from Delta clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to create, read, and write to Databricks tables from external Delta clients using the Unity REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest](https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- External access to tables with [Iceberg reads](https://docs.databricks.com/aws/en/delta/iceberg-reads) and IcebergCompatV3 is not currently supported.
- External clients cannot alter `delta.*` or `databricks.*` table properties, add or remove table features, rename columns, and add or drop `CHECK` constraints.
- External clients can't perform table maintenance operations, such as [`OPTIMIZE`](https://docs.databricks.com/aws/en/sql/language-manual/delta-optimize), [`VACUUM`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum), and [`ANALYZE`](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-analyze-compute-statistics), on managed Delta tables.
- External clients cannot create tables with generated columns, default columns, or constraint columns.
- When creating external tables, Azure Databricks recommends using Apache Spark to ensure that column definitions are in a format compatible with Apache Spark. The API does not validate the correctness of the column specification. If the specification is not compatible with Apache Spark, then Databricks Runtime might be unable to read the tables.

Note

To read tables with [row filters or column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>) attached from an external Delta client, see [Cross-engine attribute-based access controls (ABAC)](<../cross_engine_abac.md>) for required client versions and configuration.
