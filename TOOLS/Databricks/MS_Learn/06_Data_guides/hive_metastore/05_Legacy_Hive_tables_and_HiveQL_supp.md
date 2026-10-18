---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hive_metastore/05_Legacy_Hive_tables_and_HiveQL_supp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in the legacy Hive metastore - Legacy Hive tables and HiveQL support

[← Views in Hive metastore](<04_Views_in_Hive_metastore.md>) · [overview ↑](<_index.md>) · section 5/5 of [Database objects in the legacy Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about differences between Unity Catalog database objects and database objects in the legacy Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks includes some legacy support for Hive tables and HiveQL functionality. This functionality is a remnant of early versions of Azure Databricks and the Apache Hadoop ecosystem of tools. Databricks does not recommend using Hive tables or other Hive functionality, as this functionality is not optimized and lacks support in some compute configurations.

The following articles describe legacy Hive functionality:

- [Apache Hive compatibility](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-hive-compatibility)
- [CREATE TABLE with Hive format](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-hiveformat)
- [INSERT OVERWRITE DIRECTORY with Hive format](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-overwrite-directory-hive)
- [LOAD DATA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-load)
- [Integration with Hive UDFs, UDAFs, and UDTFs](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-udf-hive)
