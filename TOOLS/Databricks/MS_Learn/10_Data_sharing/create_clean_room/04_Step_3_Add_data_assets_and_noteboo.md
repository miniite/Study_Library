---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_clean_room/04_Step_3_Add_data_assets_and_noteboo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clean rooms - Step 3. Add data assets and notebooks to the clean room

[← Step 2. Create a clean room](<03_Step_2_Create_a_clean_room.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create clean rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create a clean room in Databricks to provide a secure and privacy-protecting environment where multiple parties can share sensitive enterprise data and collaborate without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/create-clean-room); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both the creator and the collaborators can add tables, volumes, views, and notebooks to the clean room.

Note

The following instructions assume you are returning to an already-created clean room to add assets. If you just created a clean room for the first time, a wizard walks you through adding data assets and notebooks. The actual UI for adding these assets is the same, regardless of whether you are guided by the wizard or not.

To add notebooks:

1. Click the **+ Add notebooks** button and browse for the notebook you want to add.
2. Name the notebook.
3. Select which collaborator can run the notebook. Select **You** to run the notebook yourself.

   ![Self-designated-runner.](<../../_media/self_designated_runner_0e7719_08fffd.png>)

   You can optionally give the notebook an alternative **Notebook name**.

   Notebooks that you share in clean rooms query data and run data analysis workloads on the tables, views, and volumes that you and any other collaborators have added to the clean room.

   If you share a notebook that includes results, those results are shared with your collaborators.

   You can use a notebook to create *output tables* that are temporarily shared to your collaborator's metastore when they run the notebook. See [Create and work with output tables in Databricks Clean Rooms](<../output_tables/_index.md>).

   To use a test dataset, download our [sample notebook](https://marketplace.databricks.com/details/25559a67-56c5-4693-96e7-2e6349d3e57a/Databricks_Clean-Room-Solutions-Audience-Overlap).

   Important

   Any notebook references to tables, views, or volumes that were added to the clean room must use the catalog name assigned when the clean room was created (“creator” for data assets added by the clean room creator, and “collaborator” for data assets added by the invited collaborator). For example, a table added by the creator could be named `creator.sales.california`.

   Likewise, verify that the notebook uses any aliases assigned to data assets that were added to the clean room.

To add a JAR analysis, or to share a JAR that notebooks can call as a user-defined function, see [Run JAR workloads in Azure Databricks clean rooms](<../clean_room_jar_task.md>).

To add assets:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.
3. Find and click the name of the clean room you want to update.
4. Click **+ Add data assets** to add tables, volumes, or views.
5. Select the data assets you want to share and click **Add data assets**.

   When you share a table, volume, or view, you can optionally add an alias. The alias name is the only name visible in the clean room.

   When you share a table, you can optionally add partition clauses that enable you to share only part of the table. For details about how to use partitions to limit what you share, see [Specify table partitions to share](<../create_share/_index.md>).

Note

If you use default storage tables in a clean room, Azure Databricks recommends enabling the **OpenSharing for Default Storage – Expanded Access** feature in your account console.

Volumes stored in default storage are accessible only when the central clean room is in the same cloud and region as the volume's storage. In a cross-cloud or cross-region clean room, only tables in default storage are accessible. See [Limitations](<../../25_Administration/default_storage.md#limitations>).

Note

You cannot share metric views in a clean room.
