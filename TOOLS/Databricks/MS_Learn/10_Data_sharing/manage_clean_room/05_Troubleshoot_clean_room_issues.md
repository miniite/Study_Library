---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_clean_room/05_Troubleshoot_clean_room_issues"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage clean rooms - Troubleshoot clean room issues

[← Enable SecureConnect for a clean room](<04_Enable_SecureConnect_for_a_clean_r.md>) · [overview ↑](<_index.md>) · section 5/5 of [Manage clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to update, monitor, and delete clean rooms. Clean rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You may encounter the following error messages or issues when you work with clean rooms.

**Other collaborators have left the clean room, so the clean room is no longer usable. Please delete this clean room securable.**

In a no-trust clean room, any collaborator can delete the central clean room. This error message means that the other collaborator deleted the central clean room, and your reference to the central clean room is no longer valid. You can only delete the clean room object in your Azure Databricks workspace. You cannot use it.

**Collaborator X already has a clean room named Y**

No collaborator can change the clean room name. This ensures that all collaborators can reference the clean room name without ambiguity. This error means that the other collaborator already has a clean room with the same name as the one you chose. Choose another clean room name.

**Please accept the Serverless terms of service before using Clean Rooms**

Serverless compute is required for central clean rooms. You do not need to enable serverless compute in your own workspace to use clean rooms. But an account admin needs to accept the serverless compute terms of service. If you need assistance, contact your Databricks representative.
