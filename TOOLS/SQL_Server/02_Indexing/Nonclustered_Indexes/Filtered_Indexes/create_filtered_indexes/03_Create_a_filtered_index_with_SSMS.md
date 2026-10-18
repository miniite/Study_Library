---
id: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes/create_filtered_indexes/03_Create_a_filtered_index_with_SSMS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Nonclustered_Indexes/Filtered_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create filtered indexes - Create a filtered index with SSMS

[← Limitations](<02_Limitations.md>) · [Create a filtered index with Transact-SQL →](<04_Create_a_filtered_index_with_Trans.md>) · section 3/4 of [Create filtered indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - A filtered index is an optimized disk-based rowstore nonclustered index especially suited to cover queries that select from a well-defined subset of data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In Object Explorer, select the plus sign to expand the database that contains the table on which you want to create a filtered index.

1. Select the plus sign to expand the **Tables** folder.

1. Select the plus sign to expand the table on which you want to create a filtered index.

1. Right-click the **Indexes** folder, point to **New Index**, and select **Non-Clustered Index...**.

1. In the **New Index** dialog box, on the **General** page, enter the name of the new index in the **Index name** box.

1. Under **Index key columns**, select **Add...**.

1. In the **Select Columns from** _table\_name_ dialog box, select the check box or check boxes of the table column or columns to be added to the index.

1. Select **OK**.

1. On the **Filter** page, under **Filter Expression**, enter SQL expression that you'll use to create the filtered index.

1. Select **OK**.

<a id="TsqlProcedure"></a>
