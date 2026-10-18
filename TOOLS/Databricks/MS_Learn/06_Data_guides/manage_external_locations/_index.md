---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations

**Learn page, split into 13 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to list, view, update, grant permissions on, manage file events for, and delete [external locations](<../cloud_storage/_index.md>).

Note

Databricks recommends governing file access using volumes. See [What are Unity Catalog volumes?](<../volumes/_index.md>).

## Sections (read in order)

1. [Describe an external location + Show grants on an external location](<01_Describe_an_external_location_Show.md>)
2. [Grant permissions on an external location](<02_Grant_permissions_on_an_external_l.md>)
3. [Assign an external location to specific workspaces](<03_Assign_an_external_location_to_spe.md>)
4. [Mark an external location as read-only](<04_Mark_an_external_location_as_read.md>)
5. [Configure an encryption algorithm on an external location (AWS S3 only)](<05_Configure_an_encryption_algorithm.md>)
6. [Set up file events for an external location](<06_Set_up_file_events_for_an_external.md>)
7. [Set up file events for an external location - Prerequisites](<07_Set_up_file_events_for_an_external.md>)
8. [Set up file events for an external location - Step 1: Confirm that Azure Databricks has access to file events in Azure Data Lake Storage or AWS S3](<08_Set_up_file_events_for_an_external.md>)
9. [Set up file events for an external location - Step 2: Choose a file event type](<09_Set_up_file_events_for_an_external.md>)
10. [Set up file events for an external location - Step 3: Enable file events for the external location using Catalog Explorer](<10_Set_up_file_events_for_an_external.md>)
11. [Set up file events for an external location - File events limitations](<11_Set_up_file_events_for_an_external.md>)
12. [Create an external location without file events](<12_Create_an_external_location_withou.md>)
13. [Modify an external location](<13_Modify_an_external_location.md>)
