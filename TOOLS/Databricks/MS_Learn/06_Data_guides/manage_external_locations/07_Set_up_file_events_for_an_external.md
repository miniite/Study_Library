---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/07_Set_up_file_events_for_an_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Set up file events for an external location - Prerequisites

[← Set up file events for an external location](<06_Set_up_file_events_for_an_external.md>) · [Set up file events for an external location - Step 1: Confirm that Azure Databricks has access to file events in Azure Data Lake Storage or AWS S3 →](<08_Set_up_file_events_for_an_external.md>) · section 7/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want Azure Databricks to configure Azure Data Lake Storage Queues or SQS queues on your behalf, your external location must reference a storage credential that gives adequate permissions to do so. See the next step for instructions.

You can also create your own Azure Data Lake storage queue or SQS queue. However, Databricks recommends against this and will not be able to provide support to set up your resources.
If you choose to do so anyway, the identity represented by the storage credential must have the following permission on those Azure Data Lake storage queues:

- Storage Queue Data Contributor

For SQS queues, the identity represented by the storage credential must have the following permissions:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:PurgeQueue`
