---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents/pages_and_extents_architecture_guide/03_System_pages"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Pages_and_Extents"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Page and extent architecture guide - System pages

[← Extents](<02_Extents.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Page and extent architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This guide describes the data structures used by pages and extents in the database engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each data file contains a small number of special system pages that track the metadata describing extents and pages. For example, system pages track which extents in a data file are allocated, and how much free space pages have. This section describes these system pages.

### GAM and SGAM pages

The Database Engine uses two types of allocation maps to record extent allocation:

- **Global Allocation Map (GAM)**

  GAM pages record the extents have been allocated. Each GAM page covers an interval of approximately 64,000 extents, or about 4 gigabytes (GiB) of data, called a *GAM interval*. The GAM page has 1 bit for each extent in the interval it covers. If the bit is `1`, the extent is free; if the bit is `0`, the extent is allocated.

- **Shared Global Allocation Map (SGAM)**

  SGAM pages record which extents are currently being used as mixed extents and also have at least one unused page. Each SGAM page also covers an interval of approximately 64,000 extents, or about 4 GiB of data. The SGAM has 1 bit for each extent in the interval it covers. If the bit is `1`, the extent is being used as a mixed extent and has a free page. If the bit is `0`, the extent isn't used as a mixed extent, or is a mixed extent where all pages are used.

To summarize, each extent has the following bit patterns set in the GAM and SGAM pages, based on its current use.

| Current use of extent | GAM bit setting | SGAM bit setting |
| --- | --- | --- |
| Free, not being used | 1 | 0 |
| Uniform extent, or full mixed extent | 0 | 0 |
| Mixed extent with free pages | 0 | 1 |

To manage extents, the Database Engine uses the following conceptual algorithms:

- To allocate a uniform extent, the Database Engine searches the GAM page for a `1` bit and sets it to `0`.
- To find a mixed extent with free pages, the Database Engine searches the SGAM page for a `1` bit.
- To allocate a mixed extent, the Database Engine searches the GAM page for a `1` bit, sets it to `0`, and then also sets the corresponding bit on the SGAM page to `1`.
- To deallocate an extent, the Database Engine makes sure that the bit on the GAM page is set to `1`, and the bit on the SGAM page is set to `0`.

<a id="ProportionalFill"></a>

#### Proportional fill allocation

The Database Engine allocates extents from those available in the filegroup using a *proportional fill allocation* algorithm. For example, in a filegroup with two files, if one file has double the free space of the other, two pages are allocated from that file for every one page allocated from the other file. This means that if allocations continue, all files in a filegroup end up with similar percentage of space used.

For more information, see [File and filegroup fill strategy](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-files-and-filegroups#file-and-filegroup-fill-strategy).

### PFS pages

**Page Free Space (PFS)** pages record the allocation status of each page and the amount of free space on each page. A PFS page has 1 byte for each page it tracks. The byte records whether the page is allocated, and if so, whether it's empty, 1 to 50 percent full, 51 to 80 percent full, 81 to 95 percent full, or 96 to 100 percent full.

After an extent has been allocated to an object, the Database Engine uses PFS pages to track which pages in the extent have data or are free. This information is used when the Database Engine allocates a new page. The amount of free space in a page is only maintained for heap and text/LOB pages. This information is used when the Database Engine has to find a page with enough free space available to hold a newly inserted row.

BTree indexes don't require page free space tracking because the point at which to insert a new row is always determined by the index key values. If a page in a BTree index doesn't have enough free space, a new page is added, and approximately half of the original page data is moved to the new page.

### GAM and PFS intervals

A new PFS, GAM, or SGAM page is added in the data file for every additional range that it keeps track of.

There's a new PFS page 8,088 pages after the first PFS page, and additional PFS pages in subsequent 8,088 page intervals. In a data file, page ID 1 is a PFS page, page ID 8088 is a PFS page, page ID 16176 is a PFS page, and so on.

Similarly, there's a pair of GAM and SGAM pages starting from pages 2 and 3 respectively, and repeating for every GAM interval of about 64,000 extents or 4 GiB.

The following diagram shows the first occurrence of PFS, GAM, and SGAM pages at the beginning of a data file following the file header page. As the file grows, new PFS, GAM, and SGAM pages appear at their respective intervals.

![Diagram showing the sequence of pages for managing extents.](<../../../_media/manage_extents_749049.svg>)

<a id="IAM"></a>

### IAM pages

An **Index Allocation Map (IAM)** page maps the extents used by an allocation unit in a GAM interval. An allocation unit is associated with a partition of a heap or index, and can be one of three types:

- IN_ROW_DATA

  Holds non-LOB data pages, or portions of LOB data that might fit in row.

- LOB_DATA

  Holds LOB data pages, used by data types such as **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, **xml**, and **json**.

- ROW_OVERFLOW_DATA

  Holds LOB data pages used by variable length data types such as **varchar**, **nvarchar**, **varbinary**, or **sql_variant** when the data exceeds the 8,060-byte row size limit.

Each partition of a heap or index always contains at least one `IN_ROW_DATA` allocation unit. It can also contain `LOB_DATA` and `ROW_OVERFLOW_DATA` allocation units, depending on the data types and the row sizes present in the partition.

Similar to a GAM or SGAM page, an IAM page covers a 4-GiB interval in a file. If the allocation unit contains extents from more than one file, or more than one 4-GiB interval of a file, multiple IAM pages are linked in an IAM chain. Therefore, each allocation unit has at least one IAM page for each file where it has extents. There might also be more than one IAM page in a file, if the range of the extents allocated to the allocation unit in the file exceeds the range that a single IAM page can record. An IAM page in a file can track extents in that file, and in any other file of the same database.

![Diagram showing the distribution of IAM pages.](<../../../_media/iam_pages_f98256.svg>)

Unlike PFS, GAM, and SGAM pages that repeat at fixed intervals, IAM pages are allocated as required for each allocation unit. The `sys.system_internals_allocation_units` system view points to the first IAM page for an allocation unit. All the IAM pages for that allocation unit are linked in an IAM chain.

> **Important**
> The `sys.system_internals_allocation_units` system view isn't supported and is subject to change. Compatibility isn't guaranteed. This view isn't available in Azure SQL Database.

![Diagram showing IAM pages linked in a chain per allocation unit.](<../../../_media/iam_chain_d31e32.svg>)

An IAM page has a header that indicates the starting extent of the range of extents mapped by that page. An IAM page also has a bitmap in which each bit represents one extent. The first bit in the map represents the first extent in the range, the second bit represents the second extent, and so on. If a bit is `0`, the extent it represents isn't allocated to the allocation unit owning the IAM page. If the bit is `1`, the extent it represents is allocated to the allocation unit owning the IAM page.

When the Database Engine has to insert a new row and no space is available in the current page, it uses IAM and PFS pages to find a page to allocate the row. For heap or text/LOB pages, it similarly uses IAM and PFS pages to find a page with sufficient space to hold the row. The Database Engine uses IAM pages to find the extents allocated to the allocation unit. For each extent, it searches the PFS pages to see if there's a page that can be used.

For BTree indexes, the insertion point of a new row is determined by the index key, but when a new page is needed, the previously described process occurs.

The Database Engine allocates a new extent to an allocation unit when it can't quickly find a page in an existing extent with sufficient space to hold the row being inserted.

### DCM and BCM pages

The Database Engine uses two types of system pages to track extents modified since the last full backup, and extents modified by bulk copy operations.

Differential Changed Map (DCM) pages speed up differential backups. Bulk Changed Map (BCM) speed up bulk copy operations when a database is using the bulk-logged recovery model. Like the GAM and SGAM pages, these structures are bitmaps in which each bit represents a single extent.

- **DCM pages**

  These pages track the extents that have changed since the last full database backup. If the bit for an extent is `1`, the extent has been modified. If the bit is `0`, the extent hasn't been modified.

  Differential backups read the DCM pages to determine which extents have been modified. This reduces the number of pages that a differential backup must read and write. The length of time that a differential backup takes is proportional to the number of extents modified since the last full database backup, and not the total size of the database.

- **BCM pages**

  These pages track the extents that have been modified by bulk-logged operations since the last transaction log backup. If the bit for an extent is `1`, the extent has been modified. If the bit is `0`, the extent hasn't been modified.

  Although BCM pages appear in all databases, they are only relevant when the database is using the bulk-logged [recovery model](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server). In this recovery model, when a transaction log backup is performed, the backup process scans BCM pages for extents that have been modified. It includes those extents in the log backup to enable recovery if the database is restored from a database backup and a sequence of transaction log backups.

  BCM pages aren't relevant in a database that is using the simple recovery model, because no bulk-logged operations are fully logged. They also aren't relevant in a database that is using the full recovery model, because that recovery model treats bulk-logged operations as fully logged operations.

The DCM and BCM pages are stored at the same GAM intervals of approximately 4 GiB as the GAM and SGAM pages. The DCM and BCM pages follow the GAM and SGAM pages in a physical file as follows:

![Diagram showing the interval distribution of special pages.](<../../../_media/special_page_order_a1cf7f.svg>)
