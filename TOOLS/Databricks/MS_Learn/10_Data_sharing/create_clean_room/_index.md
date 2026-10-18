---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_clean_room"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clean rooms

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a clean room in Databricks to provide a secure and privacy-protecting environment where multiple parties can share sensitive enterprise data and collaborate without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to create a Databricks clean room using the UI. A clean room is a secure environment for collaborative data analysis.

Key features and limitations:

- **Secure collaboration**: Clean rooms enable multiple parties to work together on sensitive enterprise data without direct access to each other's raw data.

  This extends to data kept behind a firewall or private endpoint: enable SecureConnect so that clean room compute can access it without allowlisting the clean room compute's network. See [Enable SecureConnect for a clean room](<../manage_clean_room/_index.md>).
- **Collaborator capacity**: A clean room can have ten parties, including the creator and up to nine other collaborators.
- **Metastore limit**: Azure Databricks enforces resource quotas on all clean room securable objects. See [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).

To use the REST API, see [Create a clean room](https://docs.databricks.com/api/workspace/cleanrooms/create).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Regional availability](<02_Regional_availability.md>)
3. [Step 2. Create a clean room](<03_Step_2_Create_a_clean_room.md>)
4. [Step 3. Add data assets and notebooks to the clean room](<04_Step_3_Add_data_assets_and_noteboo.md>)
