---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/clean_rooms/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Azure Databricks Clean Rooms? - Requirements

[← overview](<_index.md>) · [How does Clean Rooms work? →](<02_How_does_Clean_Rooms_work.md>) · section 1/5 of [What is Azure Databricks Clean Rooms?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use Clean Rooms, a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To be eligible to use clean rooms, you must have:

- A workspace that is enabled for serverless compute. See [Serverless compute requirements](<../../18_Compute/serverless.md#requirements>).
- A workspace that is enabled for Unity Catalog. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
- OpenSharing enabled for your Unity Catalog metastore. See [Enable OpenSharing on a metastore](<../set_up.md#enable>).

If a participant's data is in storage protected by a firewall or private endpoint, enable SecureConnect so that clean room serverless compute can access it without allowlisting the clean room compute's network, even for collaborators in other regions or clouds. See [Enable SecureConnect for a clean room](<../manage_clean_room/_index.md>).
