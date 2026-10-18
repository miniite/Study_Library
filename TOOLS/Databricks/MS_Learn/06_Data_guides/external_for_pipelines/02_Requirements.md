---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_for_pipelines/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to streaming tables and materialized views - Requirements

[← Capabilities](<01_Capabilities.md>) · [How to enable access for a dataset →](<03_How_to_enable_access_for_a_dataset.md>) · section 2/5 of [Enable external data access to streaming tables and materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to configure pipeline-managed and standalone materialized views and streaming tables for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The requirements for your datasets are:

- **Unity Catalog:** Your streaming tables and materialized views must be using Unity Catalog.
- **Databricks Runtime version:** You must be using Databricks Runtime 17.3 and above.
- **Default publishing mode:** External readability is only supported in default publishing mode. To use external readability, [migrate to the default publishing mode](<../../07_Data_Engineering/migrate_to_dpm.md>). Features that depend on external metadata, such as materialized view CDF, will work in legacy publishing mode.

The requirements for your clients are:

- **Delta API version:** The client must support Delta Lake APIs 4.0.0 or above, including deletion vectors, and must use the Unity Catalog catalog APIs for access.
- **Iceberg API version:** Alternatively, the client can access using Iceberg catalog APIs that support the *Iceberg v3 specification*.
- **Unity Catalog privileges:** The principal reading the datasets externally must have the [EXTERNAL USE SCHEMA privilege](<../admin.md#external-schema>) on the schema, and `SELECT` privilege on the table.

Note

If your client does not support these requirements, you can also use [compatibility mode](<../compatibility_mode/_index.md>), which supports all Delta and Iceberg clients, but requires creating a full copy of the dataset.
