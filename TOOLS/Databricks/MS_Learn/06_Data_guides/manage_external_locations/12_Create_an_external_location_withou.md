---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/12_Create_an_external_location_withou"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Create an external location without file events

[← Set up file events for an external location - File events limitations](<11_Set_up_file_events_for_an_external.md>) · [Modify an external location →](<13_Modify_an_external_location.md>) · section 12/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

File events are enabled by default for new external locations because they reduce costs and improve performance for ingestion workloads. If you need to create a location without file events (for example, while IAM changes are going through your approval process), you can opt out during creation.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Begin creating a new external location.
4. If the storage credential does not have file events permissions, a validation warning appears. Click **Force create** to proceed.
5. After creation, verify that file events are disabled by selecting the location and checking the file events setting.

### API

Set `enable_file_events` to `false` in the create external location request.

You can enable file events at any time by editing the external location.
