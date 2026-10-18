---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/setting_large_data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Setting Large Data in SQL Server Native Client

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Setting Large Data in SQL Server Native Client
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data](https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure Synapse Analytics](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  With the SQL Server Native Client OLE DB provider, you can set BLOB data by passing a pointer to a consumer storage object.  
  
 The consumer creates a storage object that contains the data and passes a pointer to this storage object to the provider. The provider then reads data from the consumer storage object and writes it to the BLOB column.  
  
 To pass a pointer to its own storage object, the consumer creates an accessor that binds the value of the BLOB column. The consumer then calls the **IRowsetChange::SetData** or **IRowsetChange::InsertRow** method with the accessor that binds the BLOB column. It passes a pointer to a storage interface on the storage object of the consumer.  
  
 This topic refers to functionality available with the following functions:  
  
-   IRowset:SetData  
  
-   ICommand::Execute  
  
-   IRowsetUpdate::Update

## Sections (read in order)

1. [How to Set Large Data](<01_How_to_Set_Large_Data.md>)
2. [Example](<02_Example.md>)
3. [Related content](<03_Related_content.md>)
