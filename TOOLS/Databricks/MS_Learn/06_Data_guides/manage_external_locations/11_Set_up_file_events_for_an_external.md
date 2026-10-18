---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/11_Set_up_file_events_for_an_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Set up file events for an external location - File events limitations

[← Set up file events for an external location - Step 3: Enable file events for the external location using Catalog Explorer](<10_Set_up_file_events_for_an_external.md>) · [Create an external location without file events →](<12_Create_an_external_location_withou.md>) · section 11/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

File events on external locations have the following limitations:

- The file events cache only holds metadata for files modified in the last 7 days. Therefore, it can only support incremental reads if you run Auto Loader at least once every 7 days. If you don’t run Auto Loader at least this often, it performs a full directory listing to refresh the cache and checkpoint.
- Event throughput is limited to 2000 files ingested per second.
- You cannot tag cloud resources using the `resourceTags` option. Instead, tag resources using the cloud console after the Auto Loader service creates your queue and subscription resources.
- You can't set up file events for the Unity Catalog metastore root storage location if no external location is defined for that storage location.

  You can't set up file events on storage locations that have no external location object defined in Unity Catalog. Some implementations of Unity Catalog include a metastore root storage location that is not associated with an external location. To determine if this is the case for your metastore root storage location:

  1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
  2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
  3. Click the metastore name.
  4. Go to the **Configuration** tab.
  5. If there is a **ADLS Gen 2 path** value, then your metastore root has no external location object defined for it.

     To update the metastore root storage to use an external location, click the **Remove** button. An external location will be created for you. For details, see [Remove metastore-level storage](<../../27_Unity_Catalog/manage_metastore/_index.md>).

- Azure Blob Storage is not supported.
- Uploading files to Azure Data Lake Storage using the `Azure.Storage.Blobs` library can cause high latency during file event ingestion. To avoid this, don't use this library for file uploads.
- If you use an Azure Premium storage account, automatic file event setup is not available because Azure Storage Queues are only supported on Standard storage accounts. Configure a queue in a separate Standard storage account and select `Provided` as the file event type.
- File events listen for the `FlushWithClose` event to process a file. Some Azure API usage may not emit this event, which could delay file discovery. To handle this scenario, see [Classic file notification events](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode#classic-file-notifications).
