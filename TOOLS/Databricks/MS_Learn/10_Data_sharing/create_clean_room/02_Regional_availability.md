---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_clean_room/02_Regional_availability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clean rooms - Regional availability

[← Requirements](<01_Requirements.md>) · [Step 2. Create a clean room →](<03_Step_2_Create_a_clean_room.md>) · section 2/4 of [Create clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create a clean room in Databricks to provide a secure and privacy-protecting environment where multiple parties can share sensitive enterprise data and collaborate without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every clean room runs its compute in a central clean room: an isolated, Azure Databricks-managed serverless environment. You choose the central clean room's cloud and region when you create the clean room. The cloud must match your workspace's cloud, but the region can be different.

You don't need to be in a supported region to create or join a clean room. The creator and collaborators can each be in any cloud or region, including regions that differ from one another. Only the central clean room region must be one of the supported regions.

Note

The central clean room can have a maximum of two regions other than the central clean room region among its collaborators.

Not every region can host a central clean room. Whether a region is supported depends on the serverless compute and workspace provisioning services that clean rooms require.

Note

Raw data leaves a collaborator's region to reach the central clean room region, which can incur cloud egress costs. If you have data residency requirements, choose a central clean room region that meets them.

### Supported central clean room regions

The region picker in the create UI shows the regions currently available to you. It is the authoritative source if the following list is out of date.

Central clean rooms are available in the following Azure regions:

`eastus`, `westus`, `canadacentral`, `brazilsouth`, `northeurope`, `westeurope`, `germanywestcentral`, `australiaeast`, `centralindia`, `japaneast`, `southeastasia`

## Step 1. Request the collaborator's sharing identifier

Before you can create a clean room, you must have the Clean Room sharing identifier of the organizations you will be collaborating with. The sharing identifier is a string that consists of the organization's global metastore ID + workspace ID + the contact's username (email address). Your collaborators can be in any cloud or region.

Reach out to your collaborators to request their sharing identifier. They can get the sharing identifier using the instructions in [Find your sharing identifier](<../clean_room_collaborator.md#identifier>).
