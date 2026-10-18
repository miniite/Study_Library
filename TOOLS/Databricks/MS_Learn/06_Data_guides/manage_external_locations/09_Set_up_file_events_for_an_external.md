---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/09_Set_up_file_events_for_an_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Set up file events for an external location - Step 2: Choose a file event type

[← Set up file events for an external location - Step 1: Confirm that Azure Databricks has access to file events in Azure Data Lake Storage or AWS S3](<08_Set_up_file_events_for_an_external.md>) · [Set up file events for an external location - Step 3: Enable file events for the external location using Catalog Explorer →](<10_Set_up_file_events_for_an_external.md>) · section 9/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you enable file events, you must select a file event type. The type determines whether Azure Databricks or your organization manages the notification infrastructure.

- **Automatic (recommended):** Azure Databricks creates and manages the notification infrastructure in your cloud account and validates that it is set up correctly. This is the simplest setup and requires no additional cloud configuration beyond the file events permissions.

  When you enable file events in **Automatic** mode, Azure Databricks configures your storage account to send file change notifications using Azure Event Grid and Azure Storage Queues. The Azure Databricks file events service reads file path metadata from the queue to discover new and changed files. File contents are never transmitted through this infrastructure.
- **Provided:** You create, manage, and validate the notification queue yourself, and provide the queue details to Azure Databricks. Use this mode only if your organization's security policies prohibit third-party services from creating cloud resources. Databricks cannot validate or provide support for Provided configurations; setup and troubleshooting are self-service.
