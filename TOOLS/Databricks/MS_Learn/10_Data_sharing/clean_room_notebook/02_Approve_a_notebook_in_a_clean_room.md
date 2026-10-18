---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_room_notebook/02_Approve_a_notebook_in_a_clean_room"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run notebooks in clean rooms - Approve a notebook in a clean room

[← Requirements](<01_Requirements.md>) · [Auto-approval rules →](<03_Auto_approval_rules.md>) · section 2/5 of [Run notebooks in clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to run notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/clean-room-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every notebook requires approval from all collaborators, except the uploader, before executing it.

To check the review status of a notebook:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.
3. Select the clean room from the list.
4. Select the notebook you want to run.
5. Click the **People** icon on the right to expand the collaborator section of the notebook details page.
6. The **Reviews** section provides a clear overview of which collaborators have approved, rejected, or have yet to review the notebook.

   ![Reviews section.](<../../_media/reviews_section_d30782_83b0dc.png>)

A difference view is available when a notebook has been changed from a previous version.

When running a notebook version, the following is true:

- You can only run the latest version of a notebook.
- You can only approve or reject the latest version of a notebook.
- Modifying a notebook by adding new content or changing the runner designation creates a new version, which resets the review state for all collaborators.

To access the difference view for a notebook:

1. Click the **Clock icon** on the right to expand the version history of the notebook details page.

   ![Difference view.](<../../_media/difference_view_bda155_7a432b.png>)

To approve or reject a notebook:

1. Click the **Review** button at the upper right.
2. Choose to **Approve** or **Reject** the notebook.

   ![Approve or reject a notebook.](<../../_media/approve_reject_7a0df9_15e8ad.png>)

You can update your review up to nine times, for a maximum of ten reviews per collaborator on each notebook version. However, you can always reject a notebook, even if the review limit has been reached.
