---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_clean_room/03_Grant_access_to_a_clean_room"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage clean rooms - Grant access to a clean room

[← Update a clean room](<02_Update_a_clean_room.md>) · [Enable SecureConnect for a clean room →](<04_Enable_SecureConnect_for_a_clean_r.md>) · section 3/5 of [Manage clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to update, monitor, and delete clean rooms. Clean rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here's a breakdown of clean room ownership and privilege assignment:

- The clean room owner has all privileges on the clean room.
- The clean room owner, metastore admin, and users with manage privilege can grant other principals access to the clean room.
- The creator is automatically assigned as the owner of the clean room in their Databricks account.
- The collaborator organization's metastore admin is automatically assigned ownership of the clean room in their Databricks account.
- You can transfer ownership. See [Manage object ownership](<../../27_Unity_Catalog/manage_privileges/_index.md>).

The owner, metastore admin, and users with the `MANAGE` privilege can grant the following privileges on a clean room:

- `BROWSE`, which lets you list the clean room and view details like comments, owner, assets, and run history.
- `MODIFY CLEAN ROOM`, which lets you do everything that `BROWSE` grants, plus add and remove data assets, add and remove notebooks, and update comments.
- `EXECUTE CLEAN ROOM TASK`, which lets you do everything that `BROWSE` grants, plus run notebooks in a clean room.
- `MANAGE`, which lets you do everything that `BROWSE` grants, plus grant permissions to yourself or other users, and change the owner.

To grant a principal privileges on a clean room:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Clean Rooms**.

   Alternatively, from the **Quick access** page, click the **Clean Rooms >** button.
3. Select the clean room from the list.
4. Go to the **Permissions** tab.
5. Select the user, group, or service principal, click **Grant**, and select the privileges you want to grant.

For more information about granting privileges, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).
