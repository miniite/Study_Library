---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/02_Create_an_event_session_in_SSMS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Create an event session in SSMS

[← Prerequisites](<01_Prerequisites.md>) · [Create an event session using T-SQL →](<03_Create_an_event_session_using_T_SQ.md>) · section 2/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create an Extended Events session, you tell the system:

- Which events you're interested in.
- How you want the system to report the data to you.

The demonstration opens the **New Session** dialog, shows how to use its four pages, named:

- General
- Events
- Data Storage
- Advanced

The text and supporting screenshots can be slightly different in your version of SSMS, but should still be relevant for the explanation of basic concepts.

1. Connect to a database engine instance. Extended Events are supported starting with SQL Server 2014 (12.x), in Azure SQL Database, and Azure SQL Managed Instance.

1. In Object Explorer, select **Management > Extended Events**. In Azure SQL Database, event sessions are database-scoped, so the **Extended Events** option is found under each database, not under **Management**.
1. Right-click on the **Sessions** folder and select **New Session...**. The **New Session...** dialog is preferable to **New Session Wizard**, although the two are similar.

   > **Tip**
   > In these tutorial steps, don't hit **OK** until you've advanced through all four pages: **General**, **Events**, **Data Storage**, and **Advanced**.

1. Select the **General** page. Then type `YourSession`, or any name you like, into the **Session name** text box. Don't select **OK** yet, because you still need to enter some details on other pages.

1. Select the **Events** page.

1. In the **Event library** area, in the dropdown list, choose **Event names only**.

   - Type `sql_statement` into the text box. This filters the list to show only events with `sql_statement` in the name.
   - Scroll and select the event named `sql_statement_completed`.
   - Select the right arrow button `>` to move the event to the **Selected events** box.

1. Staying on the **Events** page, select the **Configure** button. This opens the **Event configuration options** box for the selected events.

   ![Screenshot of New Session > Events > Select from the events library. sql_statement_completed is selected. The configure button is the next action.](<../../../_media/xevents_session_new_session_selected_eve_b7b8e7.png>)

1. Select the **Filter (Predicate)** tab. Next, select the new filter line that says **Click here to add a clause**. In this tutorial, will configure this filter (also known as a predicate) to capture all `SELECT` statements with a `HAVING` clause.

1. In the **Field** dropdown list, choose `sqlserver.sql_text`.
   - For **Operator**, choose `like_i_sql_unicode_string`. Here, `i` in the name of operator means case-**i**nsensitive.
   - For **Value**, type `%SELECT%HAVING%`. Here, percent signs (`%`) are wildcards standing for any character string.

   > **Note**
   > In the two-part name of the field, `sqlserver` is the package name and `sql_text` is the field name. The event we chose earlier, `sql_statement_completed`, must be in the same package as the field we choose.

   ![Screenshot of New Session > Events > Configure > Filter (Predicate) > Field.](<../../../_media/xevents_session_new_session_filter_predi_fc96ea.png>)

1. Select the **Data Storage** page.

1. In the **Targets** area, select the new Target Type line that says **Click here to add a target**. In this tutorial, we'll write our captured extended events data to an event file. This means the event data is stored in a file that we can open and view later. Starting with SQL Server 2019 (15.x), event data can also be written to be stored in Azure Storage. For Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric, event files are always stored in Azure Storage.

   - In the **Type** dropdown list, choose `event_file`.

1. In the **Properties** area, type in the full path and file name into the **File name on server** text box. You can also use the **Browse** button. The file name extension must be `xel`. In our example, we used `C:\temp\YourSession_Target.xel`.

   ![Screenshot of New Session > Data Storage > Targets > Type > event_file.](<../../../_media/xevents_session_new_session_data_storage_c24987.png>)

1. Select the **Advanced** page. By default configuration, this .xel target of the extended event session should have minimal or no impact on server performance, but these settings on the **Advanced** page can be used to increase or decrease the resources and latency.

   ![Screenshot of New Session > Advanced.](<../../../_media/xevents_session_new_sessions_advanced_64165a.png>)

1. Select the **OK** button at the bottom to create this event session.

1. Back in the SSMS **Object Explorer**, open or refresh the **Sessions** folder, and see the new node for the `YourSession` extended events session. The session isn't started yet. In this tutorial, we'll start it later.

### Edit an event session in SSMS

In the SSMS Object Explorer, you can edit your event session by right-clicking its node, and then selecting **Properties**. The same multi-page dialog is displayed.
