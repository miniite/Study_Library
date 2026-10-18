---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/04_Iceberg_metadata_generation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Iceberg metadata generation

[← Enable Iceberg reads](<03_Enable_Iceberg_reads.md>) · [Check Iceberg metadata generation status →](<05_Check_Iceberg_metadata_generation.md>) · section 4/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks triggers metadata generation asynchronously after a Delta Lake write transaction completes. This metadata generation process uses the same compute that completed the Delta Lake transaction.

You can also manually trigger Iceberg metadata generation. See [Manually trigger Iceberg metadata conversion](#manual-trigger).

To avoid write latencies associated with metadata generation, Delta Lake tables with frequent commits might group multiple Delta Lake commits into a single commit to Iceberg metadata.

Delta Lake ensures that only one metadata generation process is in progress on a given compute resource. Commits that would trigger a second concurrent metadata generation process successfully commit to Delta Lake but don't trigger asynchronous Iceberg metadata generation. This prevents cascading latency for metadata generation for workloads with frequent commits (seconds to minutes between commits).

See [Delta and Iceberg table versions](#versions).

## Delta and Iceberg table versions

Delta Lake and Iceberg allow time travel queries using table versions or timestamps stored in table metadata.

Delta Lake table versions aren't guaranteed to align with Iceberg versions by either the commit timestamp or the version ID. To verify which version of a Delta Lake table that a given version of an Iceberg table corresponds to, use the corresponding table properties. See [Check Iceberg metadata generation status](#status).
