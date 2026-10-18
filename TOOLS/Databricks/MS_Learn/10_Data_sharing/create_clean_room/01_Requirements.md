---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_clean_room/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clean rooms - Requirements

[← overview](<_index.md>) · [Regional availability →](<02_Regional_availability.md>) · section 1/4 of [Create clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create a clean room in Databricks to provide a secure and privacy-protecting environment where multiple parties can share sensitive enterprise data and collaborate without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The privileges needed to use clean rooms vary depending on the task:

| Task | Required privileges |
| --- | --- |
| View a clean room | Must be the owner of the clean room, or have one of the following privileges on the clean room: `MANAGE`, `MODIFY CLEAN ROOM`, `EXECUTE CLEAN ROOM TASK`, or `BROWSE`. |
| Update the owner of a clean room | Must be the owner of the clean room, or have the `MANAGE` privilege on the clean room. |
| Add or remove data assets in a clean room | Must be the owner of the clean room or have the `MODIFY CLEAN ROOM` privilege on the clean room. If you are not the owner of the clean room, you and the clean room owner must have `SELECT` on any table or view and `READ VOLUME` on any volume that you add, along with `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema. |
| Add or remove notebooks in a clean room | For the notebook's uploader:   - If they are the designated runner of the notebook, they must have the `EXECUTE CLEAN ROOM TASK` or `MODIFY CLEAN ROOM` privileges. - If the notebook is runnable by a collaborator, the uploader must have the `MODIFY CLEAN ROOM` privilege. |
| Update a comment in a clean room | Must be the owner of the clean room or have the `MODIFY CLEAN ROOM` privilege on the clean room. |
| Grant access to a clean room | Must be the owner, or have the `MANAGE` privilege on the clean room. |
| Delete a clean room | Must be the owner or have the `MANAGE` privilege on the clean room. |

Beyond the task-specific privileges, when a clean room is shared, the email address attached to the sharing identifier automatically becomes the owner in your collaborator's organization. See [Step 1. Request the collaborator's sharing identifier](#identifier).

To learn about permission requirements for updating clean rooms and running tasks (notebooks) in clean rooms, see [Manage clean rooms](<../manage_clean_room/_index.md>) and [Run notebooks in clean rooms](<../clean_room_notebook/_index.md>).
