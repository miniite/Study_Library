---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_clean_room/03_Step_2_Create_a_clean_room"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clean rooms - Step 2. Create a clean room

[← Regional availability](<02_Regional_availability.md>) · [Step 3. Add data assets and notebooks to the clean room →](<04_Step_3_Add_data_assets_and_noteboo.md>) · section 3/4 of [Create clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create a clean room in Databricks to provide a secure and privacy-protecting environment where multiple parties can share sensitive enterprise data and collaborate without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a clean room, you must use Catalog Explorer.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.
3. Click **Create Clean Room**.
4. Under **Clean room type**, select the collaboration model:

   - **Approval-based Clean Room** (default): All collaborators review and approve analyses before they can run. The rest of this page describes this model.
   - **Packaged Clean Room**: One collaborator (the package provider) supplies analyses for the other to run, with the provider's code and data assets hidden. See [Packaged clean rooms](<../packaged_clean_rooms.md>).
5. On the **Create Clean Room** page, enter a user-friendly name for the clean room.

   The name cannot use spaces, periods, or forward slashes (/).

   Once it's saved, the clean room name cannot be changed. Use a name that potential collaborators will find useful and descriptive.
6. Select the cloud provider and region where the central clean room will be created.

   The cloud provider must match your current workspace, but the region can be different. Consider your organization's data residency or other policies when you make your selection. For the list of supported regions, see [Regional availability](#clean-room-regions).
7. Each clean room can have up to ten collaborators. Enter the **Clean Room sharing identifier** for each collaborator. See [Step 1. Request the collaborator's sharing identifier](#identifier).

   You can test your clean room before full deployment by using either your sharing identifier or the identifier of another user in your current metastore. Doing so creates two clean rooms in your current metastore. For example, if you create a clean room titled `test_clean_room`, a second clean room named `test_clean_room_collaborator` also appears. Running notebooks with a collaborator in the same metastore functions the same as with an external collaborator. See [Run notebooks in clean rooms](<../clean_room_notebook/_index.md>).
8. Make a note of the catalog names assigned to you and your collaborators.

   All data assets added to the clean room will appear under that catalog in the central clean room, and can be referenced using that catalog in the Unity Catalog three-level namespace (`<catalog>.<schema>.<table-etc>`).
9. Select the network access policy type. This cannot be changed after the clean room is created.

   - **Full Access**: Unrestricted outbound internet access.
   - **Restricted Access**: This limits outbound access to internet destinations that you specify. See [Network policy overview](<../../26_Security_compliance/network_policies.md#network-policy-overview>) and [Manage network policies for serverless egress control](<../../26_Security_compliance/manage_network_policies/_index.md>).

![Network policy type.](<../../_media/network_policy_type_8e4f1a_953ded.png>)

Note

**Restricted access** can delay asset availability for up to ten minutes.

After you create the clean room, you can view the network access policy in the **Security** tab.

1. Click **Create Clean Room**.

If your current workspace is set to the HIPAA compliance security profile, then when you create a clean room, that setting is applied to the central clean room. Collaborators must access the clean room from a workspace with the same security profile. See [Compliance security profile](<../../26_Security_compliance/security_profile.md>).
