---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/setting_large_data/01_How_to_Set_Large_Data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Setting Large Data in SQL Server Native Client - How to Set Large Data

[← overview](<_index.md>) · [Example →](<02_Example.md>) · section 1/3 of [Setting Large Data in SQL Server Native Client](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Setting Large Data in SQL Server Native Client
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data](https://learn.microsoft.com/en-us/sql/relational-databases/native-client-ole-db-blobs/setting-large-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To pass a pointer to its own storage object, the consumer creates an accessor that binds the value of the BLOB column and then calls the **IRowsetChange::SetData** or **IRowsetChange::InsertRow** methods. To set BLOB data:  
  
1.  Create a DBOBJECT structure describing how the BLOB column should be accessed. Set the *dwFlag* element of the DBOBJECT structure to STGM_READ and set the *iid* element to IID_ISequentialStream (the interface to be exposed).  
  
2.  Set the properties in the DBPROPSET_ROWSET property group so the rowset is updatable.  
  
3.  Create a set of bindings (one of each column) by using an array of DBBINDING structures. Set the *wType* element in the DBBINDING structure to DBTYPE_IUNKNOWN, and the *pObject* element to point to the DBOBJECT structure you created.  
  
4.  Create an accessor using the binding information in the DBBINDINGS array of structures.  
  
5.  Call **GetNextRows** to fetch next rows into the rowset. Call **GetData** to read the data from the rowset.  
  
6.  Create a storage object containing the data (and also the length indicator), and then call **IRowsetChange::SetData** (or **IRowsetChange::InsertRow**) with the accessor that binds the BLOB column to set the data.
