---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/01_How_Iceberg_reads_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - How Iceberg reads work

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both Delta Lake and Apache Iceberg consist of Parquet data files and a metadata layer. When you enable Iceberg reads, Azure Databricks configures your tables to use the Universal Format (UniForm) for the metadata layer. UniForm automatically generates Iceberg metadata asynchronously alongside the Delta Lake metadata, without rewriting the Parquet data files. A single copy of the data files supports both Delta and Iceberg clients.

When using Iceberg reads, consider the following:

- Delta Lake tables with Iceberg reads enabled use Zstandard instead of Snappy as the compression codec for underlying Parquet data files.
- Iceberg metadata generation runs asynchronously on the compute used to write data to Delta Lake tables, which might increase the driver resource usage.

For documentation about the legacy UniForm `IcebergCompatV1` table feature, see [Legacy UniForm IcebergCompatV1](https://learn.microsoft.com/en-us/azure/databricks/archive/legacy/uniform).
