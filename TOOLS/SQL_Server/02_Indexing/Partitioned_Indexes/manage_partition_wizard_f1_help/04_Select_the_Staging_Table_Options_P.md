---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/manage_partition_wizard_f1_help/04_Select_the_Staging_Table_Options_P"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Partition Wizard - Select the Staging Table Options Page

[← Select Partition Switching-Out Options Page](<03_Select_Partition_Switching_Out_Opt.md>) · [Select Output Option Page →](<05_Select_Output_Option_Page.md>) · section 4/7 of [Manage Partition Wizard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Manage Partition Wizard
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Select the Staging Table Options** page to create the staging table you want to use for switching your partitioned data.  
  
 Staging tables must reside in the same filegroup of the selected partition where the source table is located. The staging table must mirror the design of both the source table and the destination table.  
  
 You can also create the same indexes in the staging table that exist in the source partition. The staging table automatically contains a constraint based on the elements of the source partition. This constraint is typically generated from the boundary value of the source partition.  
  
### UI element list  
 **Staging table name**  
 Create a name for the staging table or accept the default name displayed in the edit box.  
  
 **Switch partition**  
 Select the source partition that you want to switch out of the current table.  
  
 **New boundary value**  
 Select or enter the boundary value you want for the partition in the staging table.  
  
 **Filegroup**  
 Select a filegroup for the new table.  
  
  [In This Section](#Top)
