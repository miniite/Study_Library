---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/advanced_viewing_of_target_data_from_extended/01_Open_the_SSMS_event_viewer_UI_View"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View event data in SQL Server Management Studio - Open the SSMS event viewer UI + View event_file data in SSMS

[← overview](<_index.md>) · [Manipulate data in the display →](<02_Manipulate_data_in_the_display.md>) · section 1/2 of [View event data in SQL Server Management Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Use SQL Server Management Studio to view target data from Extended Events in detail. You can view, export, filter, and aggregate event data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Open the SSMS event viewer UI

The SSMS event viewer UI can be accessed in one of the following ways:

- Main menu **File** > **Open** > **File**, then browse for an `xel` file
- Right-click on **Extended Events** in **Object Explorer > Management**
- The **Extended Events** menu, and the **Extended Events** toolbar
- Right-clicks in the tabbed pane that displays the target data

There are various ways to view the `event_file` target data in the SSMS UI. When you specify an `event_file` target, you set its file path and name, including the `xel` extension.

- Each time the event session is started, Extended Events adds a numeric suffix to the file name, to make the file name unique.
  - *Example:* Checkpoint_Begins_ES_**0_131103935140400000**.xel
- `xel` files are binary files. They shouldn't be opened in a text editor such as Notepad.
  - Use the **File** > **Open** > **Merge Extended Event Files** dialog to open multiple event files in the SSMS event viewer UI.

SSMS can display data for most Extended Events targets. But the displays are different for the various targets. For example:

- *event_file:* Data from an event_file target is displayed in the event viewer, with filtering, aggregation, and other features available.
- *ring_buffer:* Data from a ring-buffer target is displayed as XML.

SSMS can't display data from the `etw_classic_sync_target` target.

### Open an xel file using File > Open > File

You can open a single `xel` file from the SSMS main menu, using **File** > **Open** > **File**. You can also drag-and-drop an `xel` file into SSMS.

### View target data

The **View Target Data** option displays the data that has thus far been captured. In **Object Explorer**, you can expand the nodes and then right-click:

- **Management** > **Extended Events** > **Sessions** > **[your-session]** > **[your-target-node]** > **View Target Data**.

The target data is displayed in a tabbed pane in SSMS as follows:

![Screenshot of your target > View Target Data.](<../../../_media/xevents_ssms_ui20_viewtargetdata_360582.png>)

> **Note**
> **View Target Data** displays data from all `xel` files associated with the sessions. Each **Start**-**Stop** cycle creates a file with a later time-derived numeric value added to the file name, but each file shares the same root name. Additional rollover `xel` files are also created when file size exceed the maximum file size specified with the `MAX_FILE_SIZE` parameter.

#### Watch live data

When your event session is running, you might want to watch the event data in real time, as it is received by the target.

- **Management** > **Extended Events** > **Sessions** > **[your-session]** > **Watch Live Data**.

![Screenshot of your session > Watch Live Data.](<../../../_media/xevents_ssms_ui55_watchlivedata_56b00e.png>)

The data display is updated at an interval you can specify. See **Maximum dispatch latency** at:

- **Extended Events** > **Sessions** > **[your-session]** > **Properties** > **Advanced** > **Maximum dispatch latency**

### View event data with the sys.fn_xe_file_target_read_file() function

The [sys.fn_xe_file_target_read_file()](<../../System_Objects_Reference/sys_fn_xe_file_target_read_file_transact_sql/_index.md>) function returns a rowset with each row representing a captured event. Event data is returned as XML. [XQuery](https://learn.microsoft.com/en-us/sql/xquery/xquery-language-reference-sql-server) can be used to present event data relationally.

## Export target data

Once you have event data displayed in the SSMS event viewer, you can export it to various formats by doing the following:

![Screenshot of exporting displayed data, Extended Events > Export to.](<../../../_media/xevents_ssms_ui75_menuextevent_exportto_d5cc94.png>)

1. Select **Extended Events** on the main menu.
1. Select **Export to**, and then choose a format.
