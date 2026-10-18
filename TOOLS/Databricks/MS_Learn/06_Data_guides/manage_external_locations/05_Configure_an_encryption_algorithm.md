---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/05_Configure_an_encryption_algorithm"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Configure an encryption algorithm on an external location (AWS S3 only)

[← Mark an external location as read-only](<04_Mark_an_external_location_as_read.md>) · [Set up file events for an external location →](<06_Set_up_file_events_for_an_external.md>) · section 5/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AWS supports S3 bucket policies that require encryption headers to be set by the client. See [Requiring encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html#example-bucket-policies-encryption) in the AWS documentation. If your S3 bucket requires encryption headers on requests, you must configure an encryption algorithm on the external location in Unity Catalog. This setting is used to configure the correct header when accessing data in your S3 bucket. This feature is not supported for accessing external tables shared using OpenSharing.

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Select the external location. The external location must use an IAM role for a storage credential.
4. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the **Test connection** button, and select **Edit**.
5. On the edit dialog, click **Advanced Options**.
6. Under **Encryption Algorithm** select **SSE-SE** or **SSE-KMS** depending on your encryption key.

   For **SSE-KMS**, under **Encryption KMS key arn** paste the ARN of the KMS key referenced by clients when accessing the S3 location.
7. Click **Update**.
