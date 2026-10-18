---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/csv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query/formats/csv"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read and write CSV files

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query/formats/csv)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read and write CSV files using Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query/formats/csv](https://learn.microsoft.com/en-us/azure/databricks/query/formats/csv); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CSV (comma-separated values) is a plain-text tabular format widely used for data exchange, ETL pipelines, and general-purpose data storage. Azure Databricks supports CSV for both reading and writing with Apache Spark, including schema inference, compression, malformed record handling, and rescued data.

Note

Databricks recommends the [`read_files` table-valued function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files) for SQL users to read CSV files. `read_files` is available in Databricks Runtime 13.3 LTS and above.

You can also use a temporary view. If you use SQL to read CSV data directly without using temporary views or `read_files`, the following limitations apply:

- You can't [specify data source options](#options).
- You can't [specify the schema](#specify-schema) for the data.

## Sections (read in order)

1. [Prerequisites + Usage](<01_Prerequisites_Usage.md>)
2. [Additional resources](<02_Additional_resources.md>)
