---
id: "TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML/filepropertyex_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/06_T-SQL_Programming/JSON_and_XML"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/filepropertyex-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILEPROPERTYEX (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/functions/filepropertyex-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - FILEPROPERTYEX (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/filepropertyex-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/filepropertyex-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Returns the specified extended file property value when a file name in the current database and a property name are specified. Returns NULL for files that are not in the current database or for extended file properties that do not exist. Currently, extended file properties only apply to databases that are in Azure Blob storage.  
  
 ![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)  
  
## Syntax  
  
```syntaxsql  
FILEPROPERTYEX ( name , property )  
```  
  
## Arguments  
 *name*  
 Is an expression that contains the name of the file associated with the current database for which to return property information. *file_name* is **nchar(128)**.  
  
 *property*  
 Is an expression that contains the name of the file property to return. *property* is **varchar(128)**, and can be one of the following values.  

  
|Value|Description|
|-----------|-----------------|  
|**BlobTier**|The tier of target Azure page blob. Applies only to Standard and GeneralPurpose databases that uses Azure page blob storage.|
|**AccountType**|The storage account type indicating whether it is blob storage or file storage and whether it is premium or standard storage.|
|**IsInferredTier**|Indicates whether the tier is an implicit (inferred) tier which could grow with data size, or an explicit (fixed) tier.|
|**IsPageBlob**|Indicates whether the target blob is page blob or not.|
  
## Return Types  
 **sql_variant**  
  
## Remarks  
 *file_name* corresponds to the **name** column in the **sys.master_files** or **sys.database_files** catalog view.  
  
## Examples  
 The following example returns the setting for database files:
```sql
SELECT s.file_id,
       s.type_desc,
       s.name,
       FILEPROPERTYEX(s.name, 'BlobTier') AS BlobTier,
       FILEPROPERTYEX(s.name, 'AccountType') AS AccountType,
       FILEPROPERTYEX(s.name, 'IsInferredTier') AS IsInferredTier,
       FILEPROPERTYEX(s.name, 'IsPageBlob') AS IsPageBlob
FROM sys.database_files AS s
WHERE s.type_desc IN ('ROWS', 'LOG');
```  
  
 Here's the result set.  
  
```
file_id  type_desc  name  BlobTier  AccountType  IsInferredTier  IsPageBlob
--------------------------------------------------------------------------------------
1     ROWS      data_0  P30  PremiumBlobStorage  0   1
2     LOG       log     P30  PremiumBlobStorage  0   1

(2 rows affected)
```  
  
## Related content

- [FILEGROUPPROPERTY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/filegroupproperty-transact-sql)
- [Metadata functions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/metadata-functions-transact-sql)
- [sys.sp_spaceused (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-spaceused-transact-sql)
- [sys.database_files (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-files-transact-sql)
- [sys.master_files (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-master-files-transact-sql)
