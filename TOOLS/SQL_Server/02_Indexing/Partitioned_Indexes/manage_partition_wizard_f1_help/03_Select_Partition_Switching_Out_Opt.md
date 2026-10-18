---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/manage_partition_wizard_f1_help/03_Select_Partition_Switching_Out_Opt"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Partition Wizard - Select Partition Switching-Out Options Page

[← Select Partition Switching-In Options Page](<02_Select_Partition_Switching_In_Opti.md>) · [Select the Staging Table Options Page →](<04_Select_the_Staging_Table_Options_P.md>) · section 3/7 of [Manage Partition Wizard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Manage Partition Wizard
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Select Partition Switching-Out options** page to select the partition and the staging table to hold the partitioned data that you are switching out of the partitioned table.  
  
### UI element list  
 **Partition grid**  
 Displays the partition name, **Left boundary**, **Right boundary**, **Filegroup**, and **Row count** of the partitions you selected.  
  
 **Switch out table**  
 Choose a new table or an existing table to switch-out your data to.  
  
 **New**  
 Enter a new name for the staging table you want to use for the partition to switch out of the current source table.  
  
 **Existing**  
 Select an existing staging table you want to use for the partition you want to switch out of the current source table. If the existing table contains data, this data will be overwritten with the data you are switching out.  
  
  [In This Section](#Top)
