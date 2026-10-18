---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_clean_room/02_Update_a_clean_room"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage clean rooms - Update a clean room

[← Requirements](<01_Requirements.md>) · [Grant access to a clean room →](<03_Grant_access_to_a_clean_room.md>) · section 2/5 of [Manage clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to update, monitor, and delete clean rooms. Clean rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/manage-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.

   Alternatively, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon at the top of the **Catalog** pane and select **Clean Rooms**.
3. Select the clean room from the list.
4. Make any of the following updates:

   - **Edit comment**: Click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to the comment. Comment changes apply only to the clean room securable in your Unity Catalog metastore. It does not get propagated to other collaborators.
   - **Transfer owner**: Click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to the **Owner** name.
   - **Add tables, volumes, and views**: See [Step 3. Add data assets and notebooks to the clean room](<../create_clean_room/_index.md>).
   - **Remove tables, volumes, and views**: Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu (also known as the three-dot menu) on the asset row and select **Remove data asset**.
   - **Add notebooks**: See [Step 3. Add data assets and notebooks to the clean room](<../create_clean_room/_index.md>).
   - **Update notebooks**: Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the notebook row and select **Update notebook**. In the dialog, browse for and select the updated notebook.

     Make any updates directly in the notebook before you select it in the Clean Rooms interface.
   - **Remove notebooks**: Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the notebook row and select **Delete notebook**.
