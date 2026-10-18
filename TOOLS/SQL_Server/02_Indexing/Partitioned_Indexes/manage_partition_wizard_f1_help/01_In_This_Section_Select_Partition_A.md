---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/manage_partition_wizard_f1_help/01_In_This_Section_Select_Partition_A"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Partition Wizard - In This Section + Select Partition Action Page

[← overview](<_index.md>) · [Select Partition Switching-In Options Page →](<02_Select_Partition_Switching_In_Opti.md>) · section 1/7 of [Manage Partition Wizard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Manage Partition Wizard
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## In This Section

The following sections provide help on the pages of the **Manage Partition Wizard**.  
  
 [Manage Partition Wizard (Select Partition Action Page)](#SelectPartitionAction)  
  
 [Manage Partition Wizard (Switch In Page)](#SwitchIn)  
  
 [Manage Partition Wizard (Switch Out Page)](#SwitchOut)  
  
 [Manage Partition Wizard (Select Staging Table Options Page)](#StagingTableOptions)  
  
 [Manage Partition Wizard (Select Output Option Page)](#OutputOption)  
  
 [Manage Partition Wizard (New Job Schedule Page)](#NewJob)  
  
 [Manage Partition Wizard (Summary Page)](#Summary)  
  
 [Manage Partition Wizard (Progress Page)](#Progress)

Use the **Select Partition Action** page to choose the action you want to perform on your partition.  
  
### Create a Staging Table  
 Partition switching is a common partitioning task if you have a partitioned table that you migrate data into and out of on a regular basis; for example, you have a partitioned table that stores current quarterly data, and you must move in new data and archive older data at the end of each quarter.  
  
 The wizard designs the staging table with the same partitioning column, table and column structure, and indexes, and stores the new table in the filegroup where your source partition is located.  
  
 To create a staging table to switch in or switch out partition data, select **Create a staging table for partition switching**.  
  
### Sliding Window Scenario  
 To manage your partitions in a sliding-window scenario, select **Manage partitioned data in a sliding window scenario**.  
  
### UI element list  
 **Create a staging table for partition switching**  
 Creates a staging table for the data you are switching in or switching out of the existing partitioned table.  
  
 **Switch out partition**  
 Provides options when removing a partition from the table.  
  
 **Switch in partition**  
 Provides options when adding a partition to the table.  
  
 **Manage partitioned data in a sliding window scenario**  
 Appends an empty partition to the existing table that can be used for switching in data. The wizard currently supports switching into the last partition and switching out the first partition.  
  
  [In This Section](#Top)
