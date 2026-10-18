---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_room_notebook/03_Auto_approval_rules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run notebooks in clean rooms - Auto-approval rules

[← Approve a notebook in a clean room](<02_Approve_a_notebook_in_a_clean_room.md>) · [Run a notebook in a clean room →](<04_Run_a_notebook_in_a_clean_room.md>) · section 3/5 of [Run notebooks in clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to run notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Collaborators can set up auto-approval rules for their clean room. With auto-approvals, the following is true:

- You can create auto-approval rules only for notebooks uploaded by other users, not your own. Self-authored notebooks do not require your own approval if you are the designated runner.
- In 2-person clean rooms, you can auto-approve notebooks authored by the other collaborator.
- In clean rooms with more than two collaborators, you can auto-approve notebooks authored by **Anyone** or a specific collaborator.
- Each auto-approval rule designates a single runner for the approved notebook.
- Auto-approval is the default for notebooks uploaded by another collaborator when you are the designated runner.
- Auto-approvals are optional for clean rooms where the designated runner is another collaborator.
- You can add, update, or remove auto-approvals at any time.

Note

Auto-approval rules are not available in packaged clean rooms. See [Packaged clean rooms](<../packaged_clean_rooms.md>).

To manage auto-approvals:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.
3. On the **Clean Rooms** page click the **Gear icon**
4. Select **Configure auto-approvals**.

   ![Auto approvals.](<../../_media/auto_approvals_5aaa12_e3d353.png>)
5. Configure automatic notebook approval based on matching permission rules.

   ![Configure auto approvals.](<../../_media/configure_auto_approvals_83a145_4d2d15.png>)
