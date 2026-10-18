---
id: "TOOLS/SQL_Server/08_Operations/Security/ledger_digest_management/02_Digest_management_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-digest-management"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Digest management - Digest management considerations

[← Database digests](<01_Database_digests.md>) · [overview ↑](<_index.md>) · section 2/2 of [Digest management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - This article provides information on digest management for a ledger database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-digest-management](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-digest-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Database restore

Restoring the database back to an earlier point in time, also known as [Point in Time Restore](https://learn.microsoft.com/en-us/azure/azure-sql/database/recovery-using-backups#point-in-time-restore), is an operation frequently used when a mistake occurs and users need to quickly revert the state of the database back to an earlier point in time. When uploading the generated digests to Azure Storage or Azure Confidential Ledger, the *create time* of the database is captured that these digests map to. Every time the database is restored, it's tagged with a new *create time* and this technique allows us to store the digests across different "incarnations" of the database. For SQL Server, the *create time* is the current UTC time when the digest upload is enabled for the first time. Ledger preserves the information regarding when a restore operation occurred, allowing the verification process to use all the relevant digests across the various incarnations of the database. Additionally, users can inspect all digests for different create times to identify when the database was restored and how far back it was restored to. Since this data is written in immutable storage, this information is protected as well.

> **Note**
> If you perform a native restore of a database backup in Azure SQL Managed Instance, you need to change the digest path manually using the Azure portal, PowerShell, or the Azure CLI.

### Active geo-replication and Always On availability groups

Active geo-replication or auto-failover groups can be configured for Azure SQL Database or Azure SQL Managed Instance. Replication across geographic regions is asynchronous for performance reasons and, thus, allows the secondary database to be slightly behind compared to the primary. In the event of a geographic failover, any latest data that hasn't yet been replicated is lost. Ledger will only issue database digests for data that has been replicated to geographic secondaries to guarantee that digests will never reference data that might be lost in case of a geographic failover. This only applies for automatic generation and storage of database digests. In a failover group, both primary and secondary database will have the same digest path. Even when you perform a failover, the digest path doesn't change for both primary and secondary database.

If failover group is deleted or you drop the link, both databases will behave as primary databases.
At that point the digest path of the previous secondary database will change and we'll add a folder RemovedSecondaryReplica to the path.

When your database is part of an Always On availability group or a Managed Instance link in SQL Server, the same principle as active geo-replication is used. The upload of the digests is only done if all transactions have been replicated to the secondary replicas.

## Related content

- [Ledger overview](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-overview)
- [Enable automatic digest storage](<../ledger_how_to_enable_automatic_digest_storage.md>)
- [sys.sp_generate_database_ledger_digest (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sys-sp-generate-database-ledger-digest-transact-sql)
