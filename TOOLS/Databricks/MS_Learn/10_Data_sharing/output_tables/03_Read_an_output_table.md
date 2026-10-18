---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/output_tables/03_Read_an_output_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and work with output tables in Databricks Clean Rooms - Read an output table

[← Share output with all collaborators](<02_Share_output_with_all_collaborator.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create and work with output tables in Databricks Clean Rooms](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to create Clean Rooms notebooks that share output tables, and learn how to access output tables as a collaborator who runs such notebooks in a clean room. Clean Rooms are a Databricks feature that provides a secure and privacy-protecting environment where multiple parties can work together on sensitive enterprise data without direct access to each other's data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables](https://learn.microsoft.com/en-us/azure/databricks/clean-rooms/output-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Output tables appear in a shared catalog in the notebook runner's metastore. In the Catalog Explorer **Catalog** pane, they appear in the **Shared** catalogs list.

Reading an output table is like reading any other table in Unity Catalog. You must have `SELECT` on the table, `USE CATALOG` on the shared output catalog, and `USE SCHEMA` on the automatically-generated schema. The user who ran the notebook that created the table has these permissions by default.

Note

Deleting a clean room removes all output tables and historical data from the output catalog.

### Requirements

This section describes cloud, configuration, and compute requirements for reading output tables.

#### Shared output catalog requirement

Before you can read output tables, a user must create the catalog that holds them. You only need to do this once per clean room. The owner of the clean room has permission to read and manage the output catalog by default.

**Permissions required**: `EXECUTE CLEAN ROOM TASK`

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the **Clean Rooms >** button.
3. Select the clean room from the list.
4. In the right pane, under **Output**, click **Create catalog**.
5. Enter an **Output catalog name** or accept the default, which is `<clean-room-name>_output`.

The output catalog appears in the list of **Shared** catalogs in your Catalog Explorer **Catalog** pane. Each clean room that you participate in can have one shared output catalog in your metastore.

#### Compute requirements

Queries on output tables require serverless compute. See [Connect to serverless compute](<../../18_Compute/serverless.md>).

#### Permissions required to read an output table

The user who ran the notebook that created the output table and the owner of the clean room have permission to read and manage the output table by default. All other users must have the following permissions granted to them:

- `SELECT` on the table
- `USE CATALOG` on the output catalog
- `USE SCHEMA` on the output schema

### Run the notebook

To generate shared output tables in your output catalog, a user with access to the clean room must run the notebook. See [Run notebooks in clean rooms](<../clean_room_notebook/_index.md>). Each notebook run creates a new output schema and table.

Tip

You can use Lakeflow Jobs to run notebooks and perform tasks on output tables, enabling complex workflows. See [Use Lakeflow Jobs to run clean room notebooks](<../clean_room_notebook/_index.md>).

### Find and view an output table

The user who runs the notebook that creates the output table can find a link to the output table on the notebook run history and run details pages in the **Clean Rooms** UI. In both cases, the link is in the **Output schema** field. See [Monitor clean room notebook runs](<../manage_clean_room/_index.md>).

Run history:

![Output schema link in run history](<../../_media/output_schema_run_history_2d9ee1_103d44.png>)

Run details:

![Output schema link in run details](<../../_media/output_schema_run_details_e74bc5_0d8b4a.png>)

You can also find the output catalog in the list of **Shared** catalogs in your Catalog Explorer **Catalog** pane.

## Limitations

In addition to the requirements listed in [Overview of output tables](#overview) and [Requirements](#requirements), output tables have the following limitations:

- Output tables are only supported when the clean room was created after the output table feature was released.
- Only tables are supported. Volumes and views, for example, are not.
- You are limited in the number of output tables each notebook can support. See [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
