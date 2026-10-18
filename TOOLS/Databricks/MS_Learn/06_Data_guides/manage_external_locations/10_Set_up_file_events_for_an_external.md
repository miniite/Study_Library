---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/10_Set_up_file_events_for_an_external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Set up file events for an external location - Step 3: Enable file events for the external location using Catalog Explorer

[← Set up file events for an external location - Step 2: Choose a file event type](<09_Set_up_file_events_for_an_external.md>) · [Set up file events for an external location - File events limitations →](<11_Set_up_file_events_for_an_external.md>) · section 10/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

File events are enabled by default for all new external locations. If your external location already has file events enabled, you can skip this step.

To enable file events for an existing location:

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Select the external location.
4. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Test connection** button, and select **Edit**.
5. On the edit dialog, click **Advanced Options**.
6. Select **Enable file events**.
7. Select the **File event type**:

   **Automatic**: (Recommended) select this if you want Azure Databricks to set up subscriptions and events for you.

   **Provided**: Select this if you have already configured an [Azure storage queue](https://learn.microsoft.com/en-us/azure/storage/queues/storage-queues-introduction) or [SQS queue](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configuring.html) yourself.
8. If you selected the **Provided** file event type, enter the **Queue URL** of the existing storage queue:.

   - Azure storage queue: `https://<storage account>.queue.core.windows.net/<queue>`
   - AWS SQS queue: `https://sqs.<region>.amazonaws.com/<account-ID>/<queue-name>`
9. Click **Update**.
10. Wait a few seconds and click **Test connection** on the main external location edit page to confirm that file events have been enabled successfully.
