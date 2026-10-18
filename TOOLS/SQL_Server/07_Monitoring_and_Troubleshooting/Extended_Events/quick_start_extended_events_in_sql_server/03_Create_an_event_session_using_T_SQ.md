---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/03_Create_an_event_session_using_T_SQ"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Create an event session using T-SQL

[← Create an event session in SSMS](<02_Create_an_event_session_in_SSMS.md>) · [Test an event session →](<04_Test_an_event_session.md>) · section 3/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In SSMS, you can generate a T-SQL script to create your event session as follows:

- Right-click on the event session node, then select **Script Session as > CREATE to > Clipboard**.
- Paste into any text editor.

Here's the generated `CREATE EVENT SESSION` T-SQL statement for `YourSession`:

```sql
CREATE EVENT SESSION [YourSession]
    ON SERVER -- For SQL Server and Azure SQL Managed Instance
    -- ON DATABASE -- For Azure SQL Database
    ADD EVENT sqlserver.sql_statement_completed
    (
        ACTION(sqlserver.sql_text)
        WHERE
        ( [sqlserver].[like_i_sql_unicode_string]([sqlserver].[sql_text], N'%SELECT%HAVING%')
        )
    )
    ADD TARGET package0.event_file
    (SET filename=N'C:\temp\YourSession_Target.xel');
GO
```

> **Note**
> In Azure SQL Database, use `ON DATABASE` instead of `ON SERVER`.

### Conditional DROP of the event session

Before the `CREATE EVENT SESSION` statement, you can conditionally execute a `DROP EVENT SESSION` statement, in case a session with the same name already exists. This deletes the existing session. Without this, attempting to create a session with the same name causes an error.

```sql
IF EXISTS (SELECT *
      FROM sys.server_event_sessions
      WHERE name = 'YourSession')
BEGIN
    DROP EVENT SESSION YourSession
          ON SERVER;
END
GO
```

### Start and stop the event session using T-SQL

When you create an event session, the default is for it to not start running automatically. You can start or stop your event session anytime by using the following `ALTER EVENT SESSION` T-SQL statement.

```sql
ALTER EVENT SESSION [YourSession]
      ON SERVER
    STATE = START; -- STOP;
```

You have the option of configuring the event session to automatically start when the database engine instance is started. See the `STARTUP STATE = ON` keyword in `CREATE EVENT SESSION`.

SSMS UI offers a corresponding checkbox, **Start the event session at server startup**, on the **New Session > General** page.
