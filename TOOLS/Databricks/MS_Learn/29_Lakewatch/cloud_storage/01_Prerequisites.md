---
id: "TOOLS/Databricks/MS_Learn/29_Lakewatch/cloud_storage/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/29_Lakewatch"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cloud storage - Prerequisites

[← overview](<_index.md>) · [Prepare your data for ingestion →](<02_Prepare_your_data_for_ingestion.md>) · section 1/4 of [Cloud storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Ingest files from Amazon S3, Azure Data Lake Storage, or Google Cloud Storage into a Lakewatch datasource using Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage](https://learn.microsoft.com/en-us/azure/databricks/lakewatch/ingest-data/ingestion-methods/cloud-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you create the datasource, make sure you meet the following requirements:

- **Source in Unity Catalog:** Configure your storage as a Unity Catalog volume or external location. Because Unity Catalog governs access to the source, this is the recommended path. For setup, see [Manage external locations](<../../06_Data_guides/manage_external_locations/_index.md>).
- **Run-as access to the source:** The datasource's [run-as identity](<../datasources/04_Edit_datasource_settings.md#set-the-run-as-identity>) must be able to read the source: the `READ FILES` privilege on the external location, or `READ VOLUME` on the volume. Grant this on the external location or volume in Unity Catalog, not on the identity itself. For instructions, see [Manage external locations](<../../06_Data_guides/manage_external_locations/_index.md>) or [Privileges for Unity Catalog volumes](<../../06_Data_guides/privileges.md>). Lakewatch ingests as the run-as identity, not as your user account, so your individual account-level access to the data isn't sufficient. Access the identity inherits from a parent catalog or schema, or from a group, also satisfies this requirement.
