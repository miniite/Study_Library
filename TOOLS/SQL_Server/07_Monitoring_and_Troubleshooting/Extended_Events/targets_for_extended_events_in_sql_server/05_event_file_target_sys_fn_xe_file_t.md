---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/05_event_file_target_sys_fn_xe_file_t"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - event_file target - sys.fn_xe_file_target_read_file() function

[← event_file target - Troubleshoot event sessions with event_file target in Azure Storage](<04_event_file_target_Troubleshoot_eve.md>) · [ring_buffer target →](<06_ring_buffer_target.md>) · section 5/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `event_file` target stores the data it receives in a binary format that's not human readable. The `sys.fn_xe_file_target_read_file` function lets you represent the contents of an `xel` file as a relational rowset. For more information, including usage examples, see [sys.fn_xe_file_target_read_file](<../../System_Objects_Reference/sys_fn_xe_file_target_read_file_transact_sql/_index.md>).
