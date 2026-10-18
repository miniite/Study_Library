---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/index_properties_f1_help/03_Storage_Page_Options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index Properties F1 Help - Storage Page Options

[← Options Page Options](<02_Options_Page_Options.md>) · [Spatial Page Index Options →](<04_Spatial_Page_Index_Options.md>) · section 3/4 of [Index Properties F1 Help](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Index Properties F1 Help
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this page to view or modify filegroup or partition scheme properties for the selected index. Only shows options related to the type of index.  
  
 **Filegroup**  
 Stores the index in the specified filegroup. The list only displays standard (row) filegroups. The default list selection is the PRIMARY filegroup of the database. For more information, see [Database Files and Filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-files-and-filegroups).  
  
 **Filestream filegroup**  
 Specifies the filegroup for FILESTREAM data. This list displays only FILESTREAM filegroups. The default list selection is the PRIMARY FILESTREAM filegroup. For more information, see [FILESTREAM &#40;SQL Server&#41;](<../../../08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/_index.md>).  
  
 **Partition scheme**  
 Stores the index in a partition scheme. Clicking **Partition Scheme** enables the grid below. The default list selection is the partition scheme that is used for storing the table data. When you select a different partition scheme in the list, the information in the grid is updated. For more information, see [Partitioned Tables and Indexes](<../../Partitioned_Indexes/partitioned_tables_and_indexes/_index.md>).  
  
 The partition scheme option is unavailable if there are no partition schemes in the database.  
  
 **Filestream partition scheme**  
 Specifies the partition scheme for FILESTREAM data. The partition scheme must be symmetric with the scheme that is specified in the **Partition scheme** option.  
  
 If the table is not partitioned, the field is blank.  
  
 **Partition Scheme Parameter**  
 Displays the name of the column that participates in the partition scheme.  
  
 **Table Column**  
 Select the table or view to map to the partition scheme.  
  
 **Column Data Type**  
 Displays data type information about the column.  
  
> **Note**
>  If the table column is a computed column, **Column Data Type** displays "computed column."
