---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/sparkr_migration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from SparkR to sparklyr

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration)

<!-- explainer:start -->
> **From Microsoft Learn** - Migrate from SparkR to sparklyr in Azure Databricks following SparkR deprecation in Spark 4.0, with function mappings and code examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration](https://learn.microsoft.com/en-us/azure/databricks/sparkr/sparkr-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[SparkR](https://spark.apache.org/docs/latest/sparkr.html) was developed as part of Apache Spark, and its design is familiar to users of Scala and Python, but potentially less intuitive for R practitioners. In addition, SparkR is deprecated in Spark 4.0.

In contrast, [sparklyr](https://spark.posit.co/) is focused on providing a more R-friendly experience. It leverages `dplyr` syntax, which is familiar to users of [tidyverse](https://www.tidyverse.org/) with patterns like `select()`, `filter()`, and `mutate()` for DataFrame operations.

sparklyr is the recommended R package for working with Apache Spark. This page explains differences between SparkR and sparklyr across Spark APIs, and provides information about code migration.

## Sections (read in order)

1. [Environment setup + Reading and writing data](<01_Environment_setup_Reading_and_writ.md>)
2. [Processing data](<02_Processing_data.md>)
3. [User defined functions (UDFs)](<03_User_defined_functions_UDFs.md>)
4. [Machine learning](<04_Machine_learning.md>)
5. [Performance and optimization](<05_Performance_and_optimization.md>)
