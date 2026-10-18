---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_clean_room/04_Enable_SecureConnect_for_a_clean_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage clean rooms - Enable SecureConnect for a clean room

[← Grant access to a clean room](<03_Grant_access_to_a_clean_room.md>) · [Troubleshoot clean room issues →](<05_Troubleshoot_clean_room_issues.md>) · section 4/5 of [Manage clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to update, monitor, and delete clean rooms. Clean rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SecureConnect lets a clean room provider share assets from storage behind a firewall or private endpoint without adding the clean room compute's network to an allowlist. Azure Databricks brokers the connection through a managed proxy. For an overview, requirements, and provider firewall setup, see [Share data behind a firewall with SecureConnect](<../secureconnect_provider/_index.md>).

SecureConnect also supports collaborators in other regions and clouds. Cross-region and cross-cloud reads are routed through the Azure Databricks-managed proxy.

When SecureConnect is enabled for clean rooms, it applies to all the assets you share into clean rooms. It does not affect assets that other collaborators share. You cannot enable it per clean room.

Before you enable SecureConnect, complete the provider firewall configuration described in [Step 1: Configure your storage firewall](<../secureconnect_provider/_index.md>). Collaborators on classic compute and open recipients must allowlist Azure Databricks control plane IPs for the provider's region.

To enable SecureConnect on your clean rooms:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Clean Rooms**.

   Alternatively, in the upper-right side, click **Share > Clean Rooms**.
3. In the upper-right, turn on **Enable SecureConnect**.

## Monitor clean room notebook runs

All notebook runs from all collaborators are logged on the **Runs** tab in the Clean Rooms UI. You can filter runs by status and collaborator who ran the task.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.

   Alternatively, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon at the top of the **Catalog** pane and select **Clean Rooms**.
3. Select the clean room from the list.
4. Go to the **Runs** tab.

You can also view runs for a specific notebook by selecting the notebook in the clean room UI and going to the **Runs** tab on the notebook details page.

## Monitor clean room logs

The `clean_room_events` system table logs all clean-room related events in your Azure Databricks metastore and enables you to view all actions that you and other collaborators took on your clean rooms.

To learn how to use this system table to gain insight into clean room activities, see [Clean room events system table reference](<../../25_Administration/clean_rooms/_index.md>).

## Delete a clean room

When you delete a clean room, collaborators are unable to use it, but it appears on their list of clean rooms until they delete the clean room object on their side. When you delete a clean room, running tasks are canceled immediately.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.

   Alternatively, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon at the top of the **Catalog** pane and select **Clean Rooms**.
3. Select the clean room from the list.
4. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the upper right corner of the page.
5. Select **Delete**.
6. Confirm that you want to delete the clean room, and click **Delete**.
