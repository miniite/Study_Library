---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_rooms/02_How_does_Clean_Rooms_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks Clean Rooms? - How does Clean Rooms work?

[← Requirements](<01_Requirements.md>) · [How does Clean Rooms ensure a no-trust environment? →](<03_How_does_Clean_Rooms_ensure_a_no_t.md>) · section 2/5 of [What is Azure Databricks Clean Rooms?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use Clean Rooms, a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a clean room, you create the following:

- A securable clean room object in your Unity Catalog metastore.
- The “central” clean room, which is an isolated ephemeral environment managed by Databricks.
- A securable clean room object in your collaborator's Unity Catalog metastore.

Tables, volumes (non-tabular data), views, and notebooks that either collaborator shares in the clean room are shared with the central clean room only, using OpenSharing.

Collaborators cannot see the data in other collaborators’ tables, views, or volumes, but they can see column names and column types, and they can run approved notebook code that operates over the data assets. The notebook code runs in the central clean room. Notebooks can also generate [output tables](<../output_tables/_index.md>) that let your collaborator temporarily save read-only output to their Unity Catalog metastore so they can work with it in their workspaces.

![Clean rooms simple architecture and flow, with output tables](<../../_media/clean_rooms_flow_output_108f7f_13324c.png>)
