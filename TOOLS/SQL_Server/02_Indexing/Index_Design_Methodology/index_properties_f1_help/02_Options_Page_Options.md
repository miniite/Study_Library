---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/index_properties_f1_help/02_Options_Page_Options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index Properties F1 Help - Options Page Options

[← Index Properties General Page](<01_Index_Properties_General_Page.md>) · [Storage Page Options →](<03_Storage_Page_Options.md>) · section 2/4 of [Index Properties F1 Help](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Index Properties F1 Help
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/index-properties-f1-help); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this page to view or modify various index options.

### General Options
**Auto recompute statistics**<br>
Specifies whether distribution statistics are recomputed automatically. The default is **True** which is equivalent to setting STATISTICS_NORECOMPUTE to OFF. Setting this to **False** sets STATISTICS_NORECOMPUTE to ON.

**Ignore duplicate values** <br>
Specifies the error response when an insert operation attempts to insert duplicate key values into a unique index.

True<br>
A warning message will occur when duplicate key values are inserted into a unique index. Only the rows violating the uniqueness constraint will fail.

False<br>
An error message will occur when duplicate key values are inserted into a unique index. The entire INSERT operation will be rolled back.

### Locks Options

**Allow row locks**<br>
Specifies whether row locks are allowed.

**Allow page locks**<br>
Specifies whether page locks are allowed.

### Operation Options

 **Allow online DML processing**  
 Allows users to access the underlying table or clustered index data and any associated nonclustered indexes during an index operation such as CREATE or ALTER. For more information, see [Perform Index Operations Online](<../../Index_Maintenance/perform_index_operations_online.md>).  
  
> **Note**
>  This option is not available for XML indexes, or if the index is a disabled clustered index.  
  
 **Maximum degree of parallelism**  
 Limits the number of processors to use during parallel plan execution. The default value, 0, uses the actual number of available CPUs. Setting the value to 1 suppresses parallel plan generation; setting the value to a number greater than 1 restricts the maximum number of processors used by a single query execution. This option only becomes available if the dialog box is in the **Rebuild** or **Recreate** state. For more information, see [Set the Max Degree of Parallelism Option for Optimal Performance](https://learn.microsoft.com/en-us/sql/relational-databases/policy-based-management/set-the-max-degree-of-parallelism-option-for-optimal-performance).  
  
> **Note**
>  If a value greater than the number of available CPUs is specified, the actual number of available CPUs is used.  

**Optimize for sequential key**<br>
Specifies whether or not to optimize for last-page insert contention. For more information, see [Sequential Keys](<../../Index_DDL_Reference/create_index_transact_sql/10_Sequential_keys.md#sequential-keys>).

### Storage Options

**Sort in tempdb**<br>
Specifies whether to store temporary sort results in tempdb.

True<br>
The intermediate sort results that are used to build the index are stored in tempdb. This may reduce the time required to create an index if tempdb is on a different set of disks than the user database. However, this increases the amount of disk space that is used during the index build.

False<br>
The intermediate sort results are stored in the same database as the index. For more information, see [SORT_IN_TEMPDB Option For Indexes](<../../Index_Maintenance/sort_in_tempdb_option_for_indexes/_index.md>).

**Fill factor**<br>
Specifies a percentage that indicates how full the Database Engine should make the leaf level of each index page during index creation or rebuild. fillfactor must be an integer value from 1 to 100. If fillfactor is 100, the Database Engine creates indexes with leaf pages filled to capacity.
The FILLFACTOR setting applies only when the index is created or rebuilt. The Database Engine does not dynamically keep the specified percentage of empty space in the pages.

For more information, see [Specify Fill Factor for an Index](<../../../01_Architecture_and_Storage/B-Tree_Structure/Page_Splits_and_Fill_Factor/specify_fill_factor_for_an_index.md>).

**Pad index**<br>
Specifies index padding.

True<br>
The percentage of free space that is specified by fillfactor is applied to the intermediate-level pages of the index.

False or fillfactor is not specified<br>
The intermediate-level pages are filled to near capacity, leaving sufficient space for at least one row of the maximum size the index can have, considering the set of keys on the intermediate pages.
