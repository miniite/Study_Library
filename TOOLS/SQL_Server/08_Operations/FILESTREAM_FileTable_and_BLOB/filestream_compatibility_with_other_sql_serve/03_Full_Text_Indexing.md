---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_compatibility_with_other_sql_serve/03_Full_Text_Indexing"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM compatibility with other SQL Server features - Full-Text Indexing

[← Replication](<02_Replication.md>) · [overview ↑](<_index.md>) · section 3/3 of [FILESTREAM compatibility with other SQL Server features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - FILESTREAM stores data in the file system. Read about guidelines, limitations, and tips to keep in mind when using FILESTREAM with various SQL Server features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Full-text indexing](https://learn.microsoft.com/en-us/sql/relational-databases/search/populate-full-text-indexes) works with a FILESTREAM column in the same way that it does with a **varbinary(max)** column. The FILESTREAM table must have a column that contains the file name extension for each FILESTREAM BLOB. For more information, see [Query with Full-Text Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/query-with-full-text-search), [Configure and Manage Filters for Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/configure-and-manage-filters-for-search), and [sys.fulltext_document_types &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-fulltext-document-types-transact-sql).  
  
 The full-text engine indexes the contents of the FILESTREAM BLOBs. Indexing files such as images might not be useful. When a FILESTREAM BLOB is updated it is reindexed.

## Failover Clustering

For failover clustering, FILESTREAM filegroups must be put on a shared disk. FILESTREAM must be enabled on each node in the cluster that will host the FILESTREAM instance. For more information, see [Set Up FILESTREAM on a Failover Cluster](<../set_up_filestream_on_a_failover_cluster.md>).

## SQL Server Express

SQL Server Express supports FILESTREAM. The 10-GB database size limit does not include the FILESTREAM data container.

## Contained Databases

The FILESTREAM feature requires some configuration outside of the database. Therefore a database that uses FILESTREAM or FileTable is not fully contained.  
  
 You can set database containment to PARTIAL if you want to use certain features of contained databases, such as contained users. In this case, however, you must be aware that some of the database settings are not contained in the database and are not automatically moved when the database moves.

## Related content

- [Binary Large Object (Blob) Data (SQL Server)](<../binary_large_object_blob_data_sql_server.md>)
