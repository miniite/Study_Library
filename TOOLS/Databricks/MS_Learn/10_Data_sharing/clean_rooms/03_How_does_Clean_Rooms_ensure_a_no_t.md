---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_rooms/03_How_does_Clean_Rooms_ensure_a_no_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks Clean Rooms? - How does Clean Rooms ensure a no-trust environment?

[← How does Clean Rooms work?](<02_How_does_Clean_Rooms_work.md>) · [Clean Rooms FAQ →](<04_Clean_Rooms_FAQ.md>) · section 3/5 of [What is Azure Databricks Clean Rooms?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use Clean Rooms, a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks Clean Rooms model is “no-trust.” All collaborators in a no-trust clean room have equal privileges, including the creator of the clean room. Clean Rooms is designed to prevent the running of unauthorized code and the unauthorized sharing of data. This trust is enforced explicitly by requiring all collaborators to approve a notebook before it can be run. While you can upload a notebook to yourself, it must be approved by the other collaborators before running. See  [Approve a notebook in a clean room](<../clean_room_notebook/_index.md>).

Note

Packaged clean rooms are an exception to this model. They use a provider-consumer model in which collaborators do not have equal privileges. See [Packaged clean rooms](<../packaged_clean_rooms.md>).

### Additional safeguards or restrictions

The following safeguards are in place in addition to the explicit notebook approval process mentioned above:

- After a clean room is created, it is locked down to prevent new collaborators from joining the clean room.
- If any collaborator deletes the clean room, the central clean room is void and no clean room tasks can be run by any user.
- Each clean room is limited to ten collaborators.
- You cannot rename the clean room.

  The clean room name must be unique in every collaborator's metastore, so that all collaborators can refer to the same clean room unambiguously.
- When a collaborator adds comments to a clean room securable in their workspace, these comments are not propagated to other collaborators.

### What is shared with other collaborators?

- Clean room name.
- Cloud and region of the central clean room.
- Your organization name (which can be any name you choose).
- Your clean room sharing identifier (global metastore ID + workspace ID + user email address).
- Aliases of shared tables, views, or volumes.
- Column metadata (column name or alias and type).
- Notebooks (read-only).
- [Output tables](<../output_tables/_index.md>) (read-only, temporary).
- Clean room events system table.
- Run history, including:
  - The name of the notebook that is being run
  - Collaborator that ran the notebook (not user).
  - The state of the notebook run.
  - The start time of the notebook run.

### What is shared with the central clean room?

- Everything that is listed in the previous section.
- Read-only tables, volumes, views, and notebooks.

  Tables, views, and volumes are registered in the central clean room's metastore with any supplied aliases. Data assets are shared throughout the lifecycle of the clean room.
