---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/remote_blob_store_rbs_sql_server/03_RBS_Security"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Remote Blob Store (RBS) (SQL Server) - RBS Security

[← RBS Requirements](<02_RBS_Requirements.md>) · [Key rotation script →](<04_Key_rotation_script.md>) · section 3/4 of [Remote Blob Store (RBS) (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - SQL Server Remote BLOB Store (RBS) stores binary large objects in commodity storage instead of on the main database server. Learn about this add-on component.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/remote-blob-store-rbs-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SQL Remote Blob Storage Team Blog is a good source of information about this feature. The RBS security model is described in the post at [RBS Security Model](https://learn.microsoft.com/en-us/archive/blogs/sqlrbs/rbs-security-model).  
  
### Custom providers  
 When you use a custom provider to store BLOBs outside of SQL Server, make sure that you protect the stored BLOBs with permissions and encryption options that are appropriate to the storage medium used by the custom provider.  
  
### Credential store symmetric key  
 If a provider requires the setup and use of a secret stored within the credential store, RBS uses a symmetric key to encrypt the  provider secrets which a client may use to gain authorization to the provider's blob store.  
  
-   RBS 2016 uses an **AES_128** symmetric key. SQL Server 2016 (13.x) does not allow the creation of new **TRIPLE_DES** keys except for backward compatibility reasons. For more information, see [CREATE SYMMETRIC KEY &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-symmetric-key-transact-sql).  
  
-   RBS 2014 and prior versions use a credential store which holds secrets encrypted using the **TRIPLE_DES** symmetric key algorithm which is outdated. If you are currently using **TRIPLE_DES**, Microsoft recommends that you enhance your security by following the steps in this topic to rotate your key to a stronger encryption method.  
  
 You can determine the RBS credential store symmetric key properties by executing the following Transact-SQL statement in the RBS database:   
`SELECT * FROM sys.symmetric_keys WHERE name = 'mssqlrbs_encryption_skey';` If the output from that statement shows that **TRIPLE_DES** is still used, then you should rotate this key.  
  
### Rotating the symmetric key  
 When using RBS, you should periodically rotate the credential store symmetric key. This is a common security best practice to meet organizational security policies.  One way to rotate the RBS credential store symmetric key, is to use the [script below](#Key_rotation) in the RBS database.  You can also use this script to migrate to stronger encryption strength properties, such as algorithm or key length. Backup your database prior to key rotation.  At the script's conclusion, it has some verification steps.  
If your security policies require different key properties (e.g., algorithm or key length) from the ones provided, then the script may be used as a template. Modify the key properties in two places: 1) the creation of the temporary key 2) the creation of the permanent key.

## RBS resources

**RBS blog**  
 The [RBS blog](https://learn.microsoft.com/en-us/archive/blogs/sqlrbs/) provides additional information to help you understand, deploy, and maintain RBS.
