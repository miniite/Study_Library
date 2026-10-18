---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/04_Mark_an_external_location_as_read"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Mark an external location as read-only

[← Assign an external location to specific workspaces](<03_Assign_an_external_location_to_spe.md>) · [Configure an encryption algorithm on an external location (AWS S3 only) →](<05_Configure_an_encryption_algorithm.md>) · section 4/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want users to have read-only access to an external location, you can use Catalog Explorer to mark the external location as read-only. It can take up to 60 minutes for this change to take effect across all compute resources.

Making external locations read-only:

- Prevents users from writing to files in those external locations, regardless of any write permissions granted by the Azure managed identity that underlies the storage credential, and regardless of the Unity Catalog permissions granted on that external location.
- Prevents users from inserting data into tables in those external locations.
- Prevents users from creating managed tables or volumes in those external locations.
- Blocks catalog creation using read-only external locations.
- Enables the system to validate the external location properly at creation time.

You can mark external locations as read-only when you create them.

You can also use Catalog Explorer to change read-only status after creating an external location:

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Select the external location, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu next to the **Test connection** button, and select **Edit**.
4. On the edit dialog, click **Advanced Options** and select the **Limit to read-only use** option.
5. Click **Update**.
