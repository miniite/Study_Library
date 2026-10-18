---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_clean_room/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage clean rooms - Requirements

[← overview](<_index.md>) · [Update a clean room →](<02_Update_a_clean_room.md>) · section 1/5 of [Manage clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to update, monitor, and delete clean rooms. Clean rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managing clean rooms requires the following permissions, depending on the task:

- To view a clean room in the clean room list or to view clean room details, you must be the owner of the clean room, a metastore admin, or have one of the following privileges on the clean room: `MANAGE`, `MODIFY CLEAN ROOM`, `EXECUTE CLEAN ROOM TASK`, or `BROWSE`.
- To update the owner of a clean room, you must be the owner of the clean room, a metastore admin, or have the `MANAGE` privilege on the clean room. The creator is automatically assigned as the owner of the clean room in their Databricks account. The collaborator organization's metastore admin is automatically assigned ownership of the clean room in their Databricks account. You can transfer ownership. See [Manage object ownership](<../../27_Unity_Catalog/manage_privileges/_index.md>).
- To add and remove data assets and notebooks in a clean room and to update a comment, you must be the owner of the clean room or have the `MODIFY CLEAN ROOM` privilege on the clean room.
- To grant access to a clean room, you must be the owner, a metastore admin, or have the `MANAGE` privilege on the clean room.
- To delete a clean room, you must be the owner or have the `MANAGE` privilege on the clean room.
