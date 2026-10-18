---
id: "TOOLS/Databricks/MS_Learn/21_Tables/iceberg_reads/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read Delta Lake tables with Iceberg clients - Limitations

[← VACUUM and Iceberg metadata cleanup](<08_VACUUM_and_Iceberg_metadata_cleanu.md>) · [overview ↑](<_index.md>) · section 9/9 of [Read Delta Lake tables with Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Delta Lake tables on Azure Databricks can generate Iceberg metadata automatically, allowing Iceberg clients to read Delta Lake data without rewriting files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads](https://learn.microsoft.com/en-us/azure/databricks/delta/iceberg-reads); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations exist for all tables with Iceberg reads enabled:

- Iceberg client support is read-only. Writes are not supported.
  - Iceberg reader clients might have individual limitations, regardless of Azure Databricks support for Iceberg reads. See the documentation for your chosen client.
- Deletion vectors aren't supported for Iceberg v2 reads. However, Apache Iceberg v3 supports deletion vectors. See [Use Apache Iceberg v3 features](<../iceberg_v3.md>) and [Deletion vectors in Databricks](<../deletion_vectors.md>).
- Iceberg reads can't be enabled on materialized views or streaming tables using `IcebergCompatV2`. For pipeline-managed materialized views and streaming tables, you can enable external Iceberg access using `IcebergCompatV3`. See [Enable external data access to streaming tables and materialized views](<../../06_Data_guides/external_for_pipelines/_index.md>).
- The Delta Lake table must be accessed by name (not path) to automatically trigger Iceberg metadata generation.
- Delta Lake tables with Iceberg reads enabled don't support `VOID` types.
- Some Delta Lake table features used by Iceberg reads aren't supported by some OpenSharing reader clients. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).
- The recipients of OpenSharing can read Delta Lake tables with Iceberg reads enabled as Iceberg tables using the Iceberg REST Catalog API. This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Enable sharing to external Iceberg clients](<../../10_Data_sharing/create_share/_index.md>).
- Legacy change data feed works for Delta clients when Iceberg reads are enabled but doesn't have support in Iceberg. See [Legacy change data feed for Delta Lake](<../change_data_feed/_index.md>).
