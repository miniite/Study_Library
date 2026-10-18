---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_for_pipelines/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to streaming tables and materialized views - Limitations

[← Reading data from external clients](<04_Reading_data_from_external_clients.md>) · [overview ↑](<_index.md>) · section 5/5 of [Enable external data access to streaming tables and materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to configure pipeline-managed and standalone materialized views and streaming tables for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are known limitations with external data access for streaming tables and materialized views.

- **External Writes:** External writes to pipeline datasets are not supported.
- **Path-Based Access:** External readers that require path-based access (reading directly through a storage location instead of the UC API interface) are not supported. To support path-based access, you can use [compatibility mode](<../compatibility_mode/_index.md>), which does support path-based access, but requires a full copy of the dataset.
- **Security Features:** Supporting *row-level security* or *column level masking* from external reads is not supported.
- **Time travel:** *Time travel* via this feature is not supported.
- **Catalog commits (beta):** [Catalog commits](<../../21_Tables/catalog_commits.md>) are not compatible with external data access. To use external data access on a streaming table or materialized view, you must first disable catalog commits.
- **Fabric:** Reading from Microsoft Fabric is not supported.
