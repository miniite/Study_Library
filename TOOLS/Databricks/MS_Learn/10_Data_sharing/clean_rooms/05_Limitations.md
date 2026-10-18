---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_rooms/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks Clean Rooms? - Limitations

[← Clean Rooms FAQ](<04_Clean_Rooms_FAQ.md>) · [overview ↑](<_index.md>) · section 5/5 of [What is Azure Databricks Clean Rooms?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use Clean Rooms, a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply:

- No service credential Scala libraries included in the required Databricks Runtime version.
- Volumes stored in [default storage](<../../25_Administration/default_storage.md>) are accessible in a clean room only when the central clean room is in the same cloud and region as the volume's storage. This limitation applies only to volumes in default storage, not to tables. See [Limitations](<../../25_Administration/default_storage.md#limitations>).

### Resource quotas

Azure Databricks enforces resource quotas on all Clean Room securable objects. These quotas are listed in [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). If you expect to exceed these resource limits, contact your Azure Databricks account team.

You can monitor your quota usage using the Unity Catalog resource quotas APIs. See [Monitor your usage of Unity Catalog resource quotas](https://learn.microsoft.com/en-us/azure/databricks/resources/manage-resource-quotas).

## Get started

- [Create clean rooms](<../create_clean_room/_index.md>)
- [Run notebooks in clean rooms](<../clean_room_notebook/_index.md>)
- [Run JAR workloads in Azure Databricks clean rooms](<../clean_room_jar_task.md>)
- [Packaged clean rooms](<../packaged_clean_rooms.md>)
- [Manage clean rooms](<../manage_clean_room/_index.md>)
- [Work with Azure Databricks clean rooms as an invited collaborator](<../clean_room_collaborator.md>)
