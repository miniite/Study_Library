---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/sql_server_extended_events_engine"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/sql-server-extended-events-engine"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events engine

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/sql-server-extended-events-engine)

<!-- explainer:start -->
> **From Microsoft Learn** - The Extended Events engine enables the definition of events and processing of event data, manages Extended Events, and maintains a list of sessions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/sql-server-extended-events-engine](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/sql-server-extended-events-engine); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The Extended Events engine is a collection of services and objects that:

- Enable the definition of events
- Enable processing event data
- Manage Extended Events services and objects in the system
- Maintain a list of Extended Events sessions and manage access to that list

The Extended Events engine itself doesn't provide any events or actions to take when an event fires. The processes that use the Extended Events engine define interaction with the engine. These processes add event points and supply the actions to take in response to event firing.

The following illustration shows a simplified view of an Extended Events session. For more information, see [Extended Events sessions](<sql_server_extended_events_sessions.md>).

![Diagram showing the detailed Extended Events architecture.](<../../_media/detailed_extended_event_architecture_1080ed.png>)

- Each Windows process can have one or more modules (`Win32 process`, `Win32 module`), also known as *binaries* or *executable modules*.
- Each of the Windows process modules can contain one or more Extended Events packages (`Package`), which contain one or more Extended Events objects (`Type`, `Target`, `Action`, `Map`, `Predicate`, and `Event`).
- Inside a host process, there can only be one instance of the Extended Events engine (`Extended event engine`), which:
  - Manages some aspects of the session (for example, enumerating sessions).
  - Handles dispatching (`Dispatcher`), similar to a thread pool.
  - Handles memory buffers (`Buffer`) for events. When buffers are filled, the buffers are dispatched to targets.
- After a session is created and events are optionally bound to the session (`Session context`):
  - Instances of targets (`Target instance`) can also be created and added to the session.
  - When buffers are filled, those buffers are dispatched to targets.

## Related content

- [Extended Events overview](<extended_events/_index.md>)
