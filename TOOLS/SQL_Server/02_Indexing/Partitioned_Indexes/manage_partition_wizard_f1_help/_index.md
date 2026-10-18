---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/manage_partition_wizard_f1_help"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Partition Wizard

**Learn page, split into 7 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage Partition Wizard
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  Use the **Manage Partition Wizard** to manage and modify existing partitioned tables through partition switching or the implementation of a sliding window scenario. This wizard can ease the management of your partitions and simplify the regular migration of data in and out of your tables.  
  
### To start the Manage Partition Wizard  
  
-   In SQL Server Management Studio, select the database, right-click the table on which you want to create partitions, point to **Storage**, and then click **Manage Partition**.  
  
     **Note** If **Manage Partition** is unavailable, you may have selected a table that does not contain partitions. Click **Create Partition** on the **Storage** submenu and use the **Create Partition Wizard** to create partitions in your table.  
  
 For general information about partitions and indexes, see [Partitioned Tables and Indexes](<../partitioned_tables_and_indexes/_index.md>).  
  
 This section provides the information that is required to manage, modify, and implement partitions using the **Manage Partition Wizard**.

## Sections (read in order)

1. [In This Section + Select Partition Action Page](<01_In_This_Section_Select_Partition_A.md>)
2. [Select Partition Switching-In Options Page](<02_Select_Partition_Switching_In_Opti.md>)
3. [Select Partition Switching-Out Options Page](<03_Select_Partition_Switching_Out_Opt.md>)
4. [Select the Staging Table Options Page](<04_Select_the_Staging_Table_Options_P.md>)
5. [Select Output Option Page](<05_Select_Output_Option_Page.md>)
6. [New Job Schedule Page](<06_New_Job_Schedule_Page.md>)
7. [Progress Page](<07_Progress_Page.md>)
