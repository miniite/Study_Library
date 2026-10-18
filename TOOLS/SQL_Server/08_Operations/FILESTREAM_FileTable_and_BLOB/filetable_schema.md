---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filetable_schema"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-schema"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FileTable Schema

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the pre-defined and fixed schema of FileTables, a SQL Server feature that uses a directory structure to store files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-schema](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  Describes the pre-defined and fixed schema of a FileTable.  
  
|File attribute name|type|Size|Default|Description|File system accessibility|  
|-------------------------|----------|----------|-------------|-----------------|-------------------------------|  
|**path_locator**|**hierarchyid**|variable|A **hierarchyid** that identifies the position of this item.|The position of this node in the hierarchical FileNamespace.<br /><br /> Primary key for the table.|Can be created and modified by setting the Windows path values.|  
|**stream_id**|**[uniqueidentifier] rowguidcol**||A value returned by the **NEWID()** function.|A unique ID for the FILESTREAM data.|Not applicable.|  
|**file_stream**|**varbinary(max)**<br /><br /> **filestream**|variable|NULL|Contains the FILESTREAM data.|Not applicable.|  
|**file_type**|**nvarchar(255)**|variable|NULL.<br /><br /> A create or rename operation in the file system populates the file extension value from the name.|Represents the type of the file.<br /><br /> This column can be used as the **TYPE COLUMN** when you create a full-text index.<br /><br /> **file_type** is a persisted computed column.|Calculated automatically. Cannot be set.|  
|**Name**|**nvarchar(255)**|variable|GUID value.|The file or directory name.|Can be created or modified by using Windows APIs.|  
|**parent_path_locator**|**hierarchyid**|variable|A **hierarchyid** that identifies the directory that contains this item.|The **hierarchyid** of the containing directory.<br /><br /> **parent_path_locator** is a persisted computed column.|Calculated automatically. Cannot be set.|  
|**cached_file_size**|**bigint**|||The size in bytes of the FILESTREAM data.<br /><br /> **cached_file_size** is a persisted computed column.|Although the cached file size is automatically kept up to date, it can go out of sync in unusual circumstances. To calculate the exact size, use the **DATALENGTH()** function.|  
|**creation_time**|**datetime2(4)**<br /><br /> **not null**|8 bytes|Current time.|The date and time that the file was created.|Calculated automatically. Can also be set by using Windows APIs.|  
|**last_write_time**|**datetime2(4)**<br /><br /> **not null**|8 bytes|Current time.|The date and time that the file was last updated.|Calculated automatically. Can also be set by using Windows APIs.|  
|**last_access_time**|**datetime2(4)**<br /><br /> **not null**|8 bytes|Current time.|The date and time that the file was last accessed.|Calculated automatically. Can also be set by using Windows APIs.|  
|**is_directory**|**bit**<br /><br /> **not null**|1 byte|FALSE|Indicates whether the row represents a directory. This value is calculated automatically, and cannot be set.|Calculated automatically. Cannot be set.|  
|**is_offline**|**bit**<br /><br /> **not null**|1 byte|FALSE|Offline file attribute.|Calculated automatically. Can also be set by using Windows APIs.|  
|**is_hidden**|**bit**<br /><br /> **not null**|1 byte|FALSE|Hidden file attribute.|Calculated automatically. Can also be set by using Windows APIs.|  
|**is_readonly**|**bit**<br /><br /> **not null**|1 byte|FALSE|Read-only  file attribute.|Calculated automatically. Can also be set by using Windows APIs.|  
|**is_archive**|**bit**<br /><br /> **not null**|1 byte|FALSE|Archive attribute.|Calculated automatically. Can also be set by using Windows APIs.|  
|**is_system**|**bit**<br /><br /> **not null**|1 byte|FALSE|System file attribute.|Calculated automatically. Can also be set by using Windows APIs.|  
|**is_temporary**|**bit**<br /><br /> **not null**|1 byte|FALSE|Temporary file attribute.|Calculated automatically. Can also be set by using Windows APIs.|  
  
## Related content

- [Create, alter, or drop a FileTable](<create_alter_and_drop_filetables/_index.md>)
