---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/manage_partition_wizard_f1_help/05_Select_Output_Option_Page"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Partition Wizard - Select Output Option Page

[← Select the Staging Table Options Page](<04_Select_the_Staging_Table_Options_P.md>) · [New Job Schedule Page →](<06_New_Job_Schedule_Page.md>) · section 5/7 of [Manage Partition Wizard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Manage Partition Wizard
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/manage-partition-wizard-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Select Output Option** page to specify how you want to complete the modifications to your partitions.  
  
### Create Script  
 When the wizard finishes, it creates a script in Query Editor to modify partitions in the table. Select **Create Script** if you want to review the script, and then execute the script manually.  
  
 **Script to file**  
 Generate the script to a .sql file. Specify either **Unicode** or **ANSI text**. To specify a name and location for the file, click **Browse**.  
  
 **Script to Clipboard**  
 Save the script to the Clipboard.  
  
 **Script to New Query Window**  
 Generate the script to a Query Editor window. If no editor window is open, a new editor window opens as the target for the script.  
  
### Run Immediately  
 **Run immediately**  
 Have the wizard finish modifications to the partitions when you click **Next** or **Finish**.  
  
### Schedule  
 Select to modify the table partitions at a scheduled date and time.  
  
 **Change schedule**  
 Opens the **New Job Schedule** dialog box, where you can select, change, or view the properties of the scheduled job.  
  
  [In This Section](#Top)
