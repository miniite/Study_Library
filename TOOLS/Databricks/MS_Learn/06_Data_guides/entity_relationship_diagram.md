---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/entity_relationship_diagram"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/entity-relationship-diagram"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View the Entity Relationship Diagram

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/entity-relationship-diagram)

<!-- explainer:start -->
> **From Microsoft Learn** - View primary key and foreign key relationships between tables as a graph in the Entity Relationship Diagram in Catalog Explorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/entity-relationship-diagram](https://learn.microsoft.com/en-us/azure/databricks/catalog-explorer/entity-relationship-diagram); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Entity Relationship Diagram (ERD) in Catalog Explorer shows the primary key and foreign key relationships between tables in a graph, providing a clear representation of how data entities connect. You can access the ERD from Catalog Explorer when viewing any table that contains a foreign key constraint.

For more information about primary key and foreign key constraints, see [Constraints on Azure Databricks](<../21_Tables/constraints.md>). To explore how tables connect based on query data flow rather than declared constraints, use the interactive lineage graph in Catalog Explorer instead. See [View lineage in Catalog Explorer](<../27_Unity_Catalog/data_lineage/_index.md>).

To access the ERD, do the following:

1. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. Select a schema.
3. Select a table with foreign keys defined. ![Primary key pill](<../_media/primary_key_icon_a0ef3a_4f8c6a.svg>) and ![Foreign key pill](<../_media/foreign_key_icon_b0bc05_adad3e.svg>) icons appear next to columns that are designated as primary keys or foreign keys.

   ![Table schema](<../_media/table_foreign_key_08a07f_6afa08.png>)
4. Click **View relationships** ![View relationships button](<../_media/pk_fk_view_relationships_172e78_49bc99.svg>) above the table in the **Description** section of the **Overview** tab to open the ERD.

   ![The ERD shows the primary and foreign key relationship between tables](<../_media/erd_bce466_c84744.png>)

The example diagram is generated from the Wanderbricks dataset, a simulated travel booking platform with users, hosts, properties, bookings, payments, reviews, and related tables. To explore the dataset, see [Wanderbricks dataset](<wanderbricks_dataset.md>).
