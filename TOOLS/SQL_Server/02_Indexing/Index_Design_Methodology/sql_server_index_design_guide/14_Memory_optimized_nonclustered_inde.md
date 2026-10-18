---
id: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology/sql_server_index_design_guide/14_Memory_optimized_nonclustered_inde"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Design_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Index architecture and design guide - Memory-optimized nonclustered index design guidelines

[← Memory-optimized hash index design guidelines](<13_Memory_optimized_hash_index_design.md>) · [Index metadata →](<15_Index_metadata.md>) · section 14/16 of [Index architecture and design guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/16)** - Learn about designing efficient indexes in SQL Server and Azure SQL to achieve good database and application performance. Read about index architecture and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Besides hash indexes, nonclustered indexes are the other possible index types in a memory-optimized table. For more information, see [Indexes on Memory-Optimized Tables](<../../Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>).

### Memory-optimized nonclustered index architecture

Nonclustered indexes on memory-optimized tables are implemented using a data structure called a Bw-tree, originally envisioned and described by Microsoft Research in 2011. A Bw-tree is a lock and latch-free variation of a B-tree. For more information, see [The Bw-tree: A B-tree for New Hardware Platforms](https://www.microsoft.com/research/publication/the-bw-tree-a-b-tree-for-new-hardware).

At a high level, the Bw-tree can be understood as a map of pages organized by page ID (PidMap), a facility to allocate and reuse page IDs (PidAlloc) and a set of pages linked in the page map and to each other. These three high level subcomponents make up the basic internal structure of a Bw-tree.

The structure is similar to a normal B-tree in the sense that each page has a set of key values that are ordered and there are levels in the index each pointing to a lower level and the leaf levels point to a data row. However there are several differences.

Just like with hash indexes, multiple data rows can be linked together to support versioning. The page pointers between the levels are logical page IDs, which are offsets into a page mapping table, that in turn has the physical address for each page.

There are no in-place updates of index pages. New delta pages are introduced for this purpose.

- No latching or locking is required for page updates.
- Index pages aren't a fixed size.

The key value in each nonleaf level page is the highest value that the child that it points to contains, and each row also contains that page logical page ID. On the leaf-level pages, along with the key value, it contains the physical address of the data row.

Point lookups are similar to B-trees, except that because pages are linked in only one direction, the Database Engine follows right page pointers, where each nonleaf page has the highest value of its child, rather than lowest value as in a B-tree.

If a leaf-level page has to change, the Database Engine doesn't modify the page itself. Rather, the Database Engine creates a delta record that describes the change, and appends it to the previous page. Then it also updates the page map table address for that previous page, to the address of the delta record that now becomes the physical address for this page.

There are three different operations that can be required for managing the structure of a Bw-tree: consolidation, split, and merge.

#### Delta consolidation

A long chain of delta records can eventually degrade search performance as it could require long chain traversal when searching through an index. If a new delta record is added to a chain that already has 16 elements, the changes in the delta records are consolidated into the referenced index page, and the page is then rebuilt, including the changes indicated by the new delta record that triggered the consolidation. The newly rebuilt page has the same page ID but a new memory address.

![Diagram showing the memory-optimized page mapping table.](<../../../_media/page_mapping_table_9cdedf.png>)

#### Split page

An index page in Bw-tree grows on as-needed basis starting from storing a single row to storing a maximum of 8 KB. Once the index page grows to 8 KB, a new insert of a single row causes the index page to split. For an internal page, this means when there's no more room to add another key value and pointer, and for a leaf page, it means that the row would be too large to fit on the page once all the delta records are incorporated. The statistics information in the page header for a leaf page keeps track of how much space is required to consolidate the delta records. This information is adjusted as each new delta record is added.

A split operation is done in two atomic steps. In the following diagram, assume a leaf-page forces a split because a key with value 5 is being inserted, and a nonleaf page exists pointing to the end of the current leaf-level page (key value 4).

![Diagram showing a memory-optimized index split operation.](<../../../_media/split_operation_41fc71.png>)

**Step 1:** Allocate two new pages `P1` and `P2`, and split the rows from old `P1` page onto these new pages, including the newly inserted row. A new slot in the *page mapping table* is used to store the physical address of page `P2`. Pages `P1` and `P2` aren't accessible to any concurrent operations yet. In addition, the logical pointer from `P1` to `P2` is set. Then, in one atomic step update the page mapping table to change the pointer from old `P1` to new `P1`.

**Step 2:** The nonleaf page points to `P1` but there's no direct pointer from a nonleaf page to `P2`. `P2` is only reachable via `P1`. To create a pointer from a nonleaf page to `P2`, allocate a new nonleaf page (internal index page), copy all the rows from old nonleaf page, and add a new row to point to `P2`. Once this is done, in one atomic step, update the page mapping table to change the pointer from old nonleaf page to new nonleaf page.

#### Merge page

When a `DELETE` operation results in a page having less than 10 percent of the maximum page size (8 KB), or with a single row on it, that page is merged with a contiguous page.

When a row is deleted from a page, a delta record for the delete is added. Additionally, a check is made to determine if the index page (nonleaf page) qualifies for merge. This check verifies if the remaining space after deleting the row is less than 10 percent of maximum page size. If it does qualify, the merge is performed in three atomic steps.

In the following image, assume a `DELETE` operation deletes the key value 10.

![Diagram showing a memory-optimized index merge operation.](<../../../_media/merge_operation_72e0f5.png>)

**Step 1:** A delta page representing key value `10` (blue triangle) is created and its pointer in the nonleaf page `Pp1` is set to the new delta page. Additionally a special merge-delta page (green triangle) is created, and it's linked to point to the delta page. At this stage, both pages (delta page and merge-delta page) aren't visible to any concurrent transaction. In one atomic step, the pointer to the leaf-level page `P1` in the page mapping table is updated to point to the merge-delta page. After this step, the entry for key value `10` in `Pp1` now points to the merge-delta page.

**Step 2:** The row representing key value `7` in the nonleaf page `Pp1` needs to be removed, and the entry for key value `10` updated to point to `P1`. To do this, a new nonleaf page `Pp2` is allocated and all the rows from `Pp1` are copied, except for the row representing key value `7`; then the row for key value `10` is updated to point to page `P1`. Once this is done, in one atomic step, the page mapping table entry pointing to `Pp1` is updated to point to `Pp2`. `Pp1` is no longer reachable.

**Step 3:** The leaf-level pages `P2` and `P1` are merged and the delta pages removed. To do this, a new page `P3` is allocated and the rows from `P2` and `P1` are merged, and the delta page changes are included in the new `P3`. Then, in one atomic step, the page mapping table entry pointing to page `P1` is updated to point to page `P3`.

### Performance considerations for memory-optimized nonclustered indexes

The performance of a nonclustered index is better than with hash indexes when querying a memory-optimized table with inequality predicates.

A column in a memory-optimized table can be part of both a hash index and a nonclustered index.

When a key column in a nonclustered index has many duplicate values, performance can degrade for updates, inserts, and deletes. One way to improve performance in this situation is to add a column that has better selectivity in the index key.
