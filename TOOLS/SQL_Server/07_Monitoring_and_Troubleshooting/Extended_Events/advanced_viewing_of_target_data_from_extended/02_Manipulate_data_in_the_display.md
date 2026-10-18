---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/advanced_viewing_of_target_data_from_extended/02_Manipulate_data_in_the_display"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View event data in SQL Server Management Studio - Manipulate data in the display

[← Open the SSMS event viewer UI + View event_file data in SSMS](<01_Open_the_SSMS_event_viewer_UI_View.md>) · [overview ↑](<_index.md>) · section 2/2 of [View event data in SQL Server Management Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Use SQL Server Management Studio to view target data from Extended Events in detail. You can view, export, filter, and aggregate event data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SSMS UI offers you several ways to manipulate the data, beyond merely viewing the data as is.

### Context menus in the data display

Different places in the data display offer different context menus when you right-click.

#### Right-click a data cell

The following screenshot shows the content menu you get when you right-click cell in the data display. The screenshot also shows the expansion of the **Copy** menu item.

![Screenshot showing right-click a cell, in the data display.](<../../../_media/xevents_ssms_ui25_rightclickcell_814c18.png>)

#### Right-click a column header

The following screenshot shows the context menu from a right-click of the **timestamp** header.

![Screenshot showing right-click a column header, in the data display, or details grid.](<../../../_media/xevents_ssms_ui40_toolbar_1b4fcf.png>)

### Choose columns, merge columns

The **Choose Columns** option enables you to control which data columns are displayed. You can find the **Choose Columns** menu item in a few different places:

- On the **Extended Events** menu.
- On the **Extended Events** toolbar.
- On the context menu of a header in the data display.

When you select **Choose Columns**, the dialog of the same name is displayed.

![Screenshot showing choose Columns dialog, also offers Merge columns options.](<../../../_media/xevents_ssms_ui35_choosecolumns_b10da5.png>)

#### Merge columns

The **Choose Columns** dialog has a section devoted to the merging of multiple columns into one, for the purposes of display and data export.

### Filters

The filters in the SSMS event viewer can:

- Restrict returned data by the **timestamp** column
- Filter by a column value

The relationship between the time filter and columns filter is a Boolean `AND`.

![Screenshot of time range, and column filters, on the Filters dialog.](<../../../_media/xevents_ssms_ui45_filters_a5adfd.png>)

### <a id="grouping-and-aggregation"></a> Group and aggregation

Grouping rows together by matching values in a given column, is the first step toward the summary aggregation of data.

#### Grouping

On the **Extended Events** toolbar, the **Grouping** button starts a dialog you can use to group the displayed data by a given column. The next screenshot shows a dialog being used to group by the *name* column.

![Screenshot showing the toolbar with Grouping selected and the Grouping dialog box.](<../../../_media/xevents_ssms_ui53_grouping_b5fede.png>)

After grouping is completed, the display has a new look, as shown next.

![Screenshot of new display look after Grouping.](<../../../_media/xevents_ssms_ui54_grouped_a97fa3.png>)

#### Aggregation

After the displayed data has been grouped, you can proceed to aggregate data in other columns. The next screenshot shows the grouped data is being aggregated by *count*.

![Screenshot showing the toolbar with Aggregation selected and the Aggregation dialog box.](<../../../_media/xevents_ssms_ui51_aggregdialogcount_162084.png>)

After the aggregation is completed, the display has a new look, as shown next.

![Screenshot of the display showing that a COUNT value has been added.](<../../../_media/xevents_ssms_ui52_aggregnewdisplay_cb972d.png>)

### View run time query plan

The `query_post_execution_showplan` event enables you to see the actual query plan (with runtime statistics included) in the SSMS UI. When the **Details** pane is visible, you can see the graphical query plan in the **Query Plan** tab. By hovering over a node on the query plan, you can see a list of property names and their values for the plan node.

![Screenshot of Query Plan, with properties list for one node.](<../../../_media/xevents_ssms_ui60_showplangraph_27fad3.png>)

## Related content

- [Extended Events overview](<../extended_events/_index.md>)
