---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/06_Set_up_file_events_for_an_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Set up file events for an external location

[← Configure an encryption algorithm on an external location (AWS S3 only)](<05_Configure_an_encryption_algorithm.md>) · [Set up file events for an external location - Prerequisites →](<07_Set_up_file_events_for_an_external.md>) · section 6/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

External locations with file events do not give Azure Databricks more access to your data than external locations without file events. For more information, see [File events FAQ](<../file_events_faq.md>).

If you want to ingest change notifications that are pushed by the cloud provider, enabling file events for the external location has the following advantages:

- Makes it easier to set up file notifications for Auto Loader. Specifically, it enables incremental file discovery with notification-like performance in Auto Loader by setting `cloudFiles.useManagedFileEvents` to `true`. See [Configure Auto Loader streams in file notification mode](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode).
- Improves the efficiency and capacity of file arrival triggers for jobs. See [Trigger jobs when new files arrive](<../../07_Data_Engineering/file_arrival_triggers/_index.md>).

For a detailed overview of how file events interact with ingestion, see [Auto Loader with file events overview](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-events-explained). For common questions about file events, including cost, security, and setup, see [File events FAQ](<../file_events_faq.md>).
