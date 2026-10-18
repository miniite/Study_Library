---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/01_event_file_target"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - event_file target

[← overview](<_index.md>) · [event_file target - Create an event session with event_file target in the local file system →](<02_event_file_target_Create_an_event.md>) · section 1/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `event_file` target writes event session output from memory buffers to a disk file or to a blob in Azure Storage.

- You specify the `filename` parameter in the `ADD TARGET` clause. The file extension must be `xel`.

- The file name you choose is used by the system as a prefix to which a date-time based numeric value is appended, followed by the `xel` extension.

- You can optionally specify the `MAX_FILE_SIZE` parameter. It defines the maximum size in megabytes (MB) to which the file can grow before a new file is created.

- You can optionally specify the `MAX_ROLLOVER_FILES` option to choose the maximum number of files to retain in the file system in addition to the current file. The default value is `UNLIMITED`. When `MAX_ROLLOVER_FILES` is evaluated, if the number of files exceeds the `MAX_ROLLOVER_FILES` setting, the older files are deleted.

> **Note**
>
> Prior to May 2026, the `MAX_ROLLOVER_FILES` option had no effect for the `event_file` targets using blobs in Azure Storage.
>
> Starting from May 2026, the `MAX_ROLLOVER_FILES` option can be used to retain only the specified number of the most recent blobs. You must create a new event session and specify `MAX_ROLLOVER_FILES` in the `ADD TARGET` clause. For more information, see [Create an event session with event_file target in Azure Storage in T-SQL](#create-an-event-session-with-event_file-target-in-azure-storage-in-t-sql).
>
> Support for `MAX_ROLLOVER_FILES` with Azure Storage blobs is currently **in preview** in Azure SQL Database and SQL database in Fabric only.

> **Important**
> Depending on the events added to a session, the files produced by the `event_file` target might contain sensitive data. Carefully review the file system and share permissions on the directory and individual `.xel` files, including inherited access, to avoid granting unnecessary read access. Follow the [principle of least privilege](https://learn.microsoft.com/en-us/entra/identity-platform/secure-least-privileged-access). To reduce the risk of collecting sensitive data inadvertently, avoid long-running event sessions if they might collect sensitive data.

> **Note**
> Azure SQL Database and Azure SQL Managed Instance only support blobs in [Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create) as the value of the `filename` parameter. For an `event_file` code example for Azure SQL Database, SQL database in Fabric, or Azure SQL Managed Instance, see [Create an event session with an event_file target in Azure Storage](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-code-event-file).
