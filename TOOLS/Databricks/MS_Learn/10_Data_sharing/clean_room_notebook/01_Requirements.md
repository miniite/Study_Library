---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_room_notebook/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run notebooks in clean rooms - Requirements

[← overview](<_index.md>) · [Approve a notebook in a clean room →](<02_Approve_a_notebook_in_a_clean_room.md>) · section 1/5 of [Run notebooks in clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to run notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage and run a notebook in a clean room, you must:

| Task | Requirement | Required privileges | Description |
| --- | --- | --- | --- |
| Managing a notebook | No unique requirements | **For the notebook's uploader:**   - If they are the designated runner, they must have `EXECUTE CLEAN ROOM TASK` or `MODIFY CLEAN ROOM` privileges. - If a collaborator is the designated runner, the uploader must have the `MODIFY CLEAN ROOM` privilege. | General management tasks for a notebook in the clean room. |
| Running a notebook | Every collaborator, except the uploader, must approve the notebook. A designated runner runs the notebook. | `EXECUTE CLEAN ROOM TASK` | If the runner of the notebook did not upload it, they must approve the notebook before it can be run. This explicit approval can be automated through the default auto-approval rule. See [Auto-approval rules](#auto). |
| Approving or rejecting a notebook | None | `MODIFY CLEAN ROOM` | Allows you to approve or reject notebooks before they can be run. |
| Managing auto-approval rules | Auto-approvals can only be applied to notebooks authored by collaborators other than the runner. | Clean room owner or `MANAGE` privilege. | Controls the automatic approval of notebooks. |
| Collaborator capacity | A clean room can include up to 10 collaborators. | None | This includes the creator and up to 9 other collaborators. |

The creator is automatically assigned as the owner of the clean room in their Databricks account. The collaborator organization's metastore admin is automatically assigned ownership of the clean room in their Databricks account. You can transfer ownership. See [Manage object ownership](<../../27_Unity_Catalog/manage_privileges/_index.md>).

## Uploading a notebook and designating runners

When a collaborator adds a notebook to the clean room:

- They are considered the uploader of that notebook in the clean room.
- When adding a notebook, the uploader must designate which collaborator is the designated runner of the notebook. The designated runner is permitted to run the notebook.
- There can only be one designated runner.
- You can assign yourself as the designated runner of the notebook.

  ![Self-designated-runner.](<../../_media/self_designated_runner_0e7719_08fffd.png>)

See [Step 3. Add data assets and notebooks to the clean room](<../create_clean_room/_index.md>)
