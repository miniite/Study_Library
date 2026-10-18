---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/index_properties_f1_help/01_Index_Properties_General_Page"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index Properties F1 Help - Index Properties General Page

[← overview](<_index.md>) · [Options Page Options →](<02_Options_Page_Options.md>) · section 1/4 of [Index Properties F1 Help](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Index Properties F1 Help
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the General page to view or modify index properties for the selected table or view. The options for each page may change based on the type of index selected.  
  
 **Table name**  
 Displays the name of the table or view that the index was created on. This field is read-only. To select a different table, close the Index Properties page, select the correct table, and then open the Index Properties page again.  
  
 Spatial indexes cannot be specified on indexed views. Spatial indexes can be defined only for a table that has a primary key. The maximum number of primary key columns on the table is 15. The combined per-row size of the primary-key columns is limited to a maximum of 895 bytes.  
  
 **Index name**  
 Displays the name of the index. This field is read-only for an existing index. When creating a new index, type the name of the index.  
  
 **Index type**  
 Indicates the type of index. For new indexes, indicates the type of index selected when opening the dialog box. Indexes can be: **Clustered**, **Nonclustered**, **Primary XML**, **Secondary XML**, **Spatial**, **Clustered columnstore**, or **Nonclustered Columnstore**.  
  
 **Note** Only one clustered index is allowed for each table. Only one xVelocity memory optimized columnstore index is allowed for each table.  
  
 **Unique**  
 Selecting this check box makes the index unique. No two rows are permitted to have the same index value. By default, this check box is cleared. When modifying an existing index, index creation will fail if two rows have the same value. For columns where NULL is permitted, a unique index permits one NULL value.  
  
 If you select **Spatial** in the **Index type** field, the **Unique** check box is dimmed.  
  
 **Index key columns**  
 Add the desired columns to the **Index key columns** grid. When more than one column is added, the columns must be listed in the order desired. The column order in an index can have a great impact on the index performance.  
  
 No more than 16 columns can participate in a single composite index. For greater than 16 columns, see included columns at the end of this topic.  
  
 A spatial index can be defined only on a single column that contains a spatial data type (a *spatial column*).  
  
 **Name**  
 Displays the name of the column that participates in the index key.  
  
 **Sort Order**  
 Specifies the sort direction of the selected index column, either **Ascending** or **Descending**.  
  
> **Note**
>  If the index type is **Primary XML** or **Spatial**, this column does not appear in the table.  
  
 **Data Type**  
 Displays the data type information.  
  
> **Note**
>  If the table column is a computed column, **Data type** displays "computed column."  
  
 **Size**  
 Displays the maximum number of bytes required to store the column data type. Displays zero (0) for a spatial or XML column.  
  
 **Identity**  
 Displays whether the column participating in the index key is an identity column.  
  
 **Allow NULLs**  
 Displays whether the column participating in the index key allows NULL values to be stored in the table or view column.  
  
 **Add**  
 Adds a column to the index key. Select table columns from the **Select Columns from** *\<table name>* dialog box that appears when you click **Add**. For a spatial index, after you select one column, this button is dimmed.  
  
 **Remove**  
 Removes the selected column from participation in the index key.  
  
 **Move Up**  
 Moves the selected column up in the index key grid.  
  
 **Move Down**  
 Moves the selected column down in the index key grid.  
  
 **Columnstore columns**  
 Click **Add** to select columns for the columnstore index. For limitations on a columnstore index, see [CREATE COLUMNSTORE INDEX &#40;Transact-SQL&#41;](<../../Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/_index.md>).  
  
 **Included columns**  
 Include nonkey columns in the nonclustered index. This option allows you to bypass the current index limits on the total size of an index key and the maximum number of columns participating in an index key by adding columns as nonkey columns in the leaf level of the nonclustered index. For more information, see [Create Indexes with Included Columns](<../../Nonclustered_Indexes/Covering_and_Included_Columns/create_indexes_with_included_columns.md>)

## Select (Index) Columns Dialog Box

Use this page to add columns to the **Index Properties General** page when creating or modifying an index.  
  
 **Check box**  
 Select to add columns.  
  
 **Name**  
 Name of the column.  
  
 **Data Type**  
 The data type of the column.  
  
 **Bytes**  
 The size of the column in bytes.  
  
 **Identity**  
 Displays **Yes** for identity columns, and **No** when the column is not an identity column.  
  
 **Allow Nulls**  
 Displays **Yes** when the table definition allows null values for the column. Displays **No** when the table definition does not allow nulls for the column.
