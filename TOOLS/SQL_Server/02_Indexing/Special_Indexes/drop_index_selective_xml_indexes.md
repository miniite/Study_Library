---
id: "TOOLS/SQL_Server/02_Indexing/Special_Indexes/drop_index_selective_xml_indexes"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Special_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-selective-xml-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# DROP INDEX (Selective XML Indexes)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-selective-xml-indexes)

<!-- explainer:start -->
> **From Microsoft Learn** - DROP INDEX (Selective XML Indexes)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-selective-xml-indexes](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-index-selective-xml-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Drops an existing selective XML index or secondary selective XML index in SQL Server. For more information, see [Selective XML Indexes &#40;SXI&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/xml/selective-xml-indexes-sxi).  
  
 ![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)  
  
## Syntax  
  
```syntaxsql
DROP INDEX index_name ON <object>  
    [ WITH ( <drop_index_option> [ ,...n ] ) ]  
  
<object> ::=  
{ database_name.schema_name.table_or_view_name | schema_name.table_or_view_name | table_or_view_name }  
  
<drop_index_option> ::=  
{  
    MAXDOP = max_degree_of_parallelism  
    | ONLINE = { ON | OFF }  
}  
```  
  
##  <a name="Arguments"></a> Arguments  
 *index_name*  
 Is the name of the existing index to drop.  
  
 *\< object>* 
 Is the table that contains the indexed XML column. Use one of the following formats:  
  
-   `database_name.schema_name.table_name`  
  
-   `database_name..table_name`  
  
-   `schema_name.table_name`  
  
-   `table_name`  
  
 *\<drop_index_option>* 
 For information about the drop index options, see [DROP INDEX &#40;Transact-SQL&#41;](<../Index_DDL_Reference/drop_index_transact_sql/_index.md>).  
  
## Security  
  
### Permissions  
 ALTER permission on the table or view is required to run DROP INDEX. This permission is granted by default to the sysadmin fixed server role and the db_ddladmin and db_owner fixed database roles.  
  
## Example  
 The following example shows a DROP INDEX statement.  
  
```sql  
DROP INDEX sxi_index ON tbl;  
```  
  
## Related content

- [Selective XML indexes (SXI)](https://learn.microsoft.com/en-us/sql/relational-databases/xml/selective-xml-indexes-sxi)
- [Create, alter, and drop selective XML indexes](https://learn.microsoft.com/en-us/sql/relational-databases/xml/create-alter-and-drop-selective-xml-indexes)
