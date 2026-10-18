---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/manage/04_Create_multi_page_reports"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author dashboards - Create multi-page reports

[← Draft and collaborate on a dashboard](<03_Draft_and_collaborate_on_a_dashboa.md>) · [Bookmarks →](<05_Bookmarks.md>) · section 4/5 of [Author dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn the basics of creating, viewing, organizing, and managing dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

New dashboards start with a single page named **Untitled page**. To edit the name of a page, double-click the title and enter the new name into the text field. Naming conflicts resolve automatically by appending a number to the title. For information about page limits, see [Dashboard limits](<../limits.md>).

To view the content on a page, click the title to select it.

### Add and remove pages

To add a new page:

- Click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon to the right of the current page title on the canvas. By default, your new page is named **Untitled page**.
- (Optional) Double-click the page title and enter a new name to rename the page.

To remove a page:

- Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the page title.
- Click **Delete** to delete the page.

Note

Deleting a page also deletes all of the widgets on that page. If you delete all pages, click **Create a page** to start building your dashboard again.

### Clone a page

To clone a page:

1. Click the page title to select it.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) in the title tile, then click **Clone**.

The new page is an exact copy of the original, including all widgets. The underlying datasets remain unchanged.

### Copy pages across dashboards

You can copy a page from one dashboard and paste it into another dashboard.

To copy a page across dashboards:

1. In the source dashboard, click the page name in the page tab bar to select it.
2. Press `Command-C` (Mac) or `Ctrl-C` (Windows/Linux) to copy the page.
3. Navigate to the target dashboard and ensure it's in draft mode.
4. Press `Command-V` (Mac) or `Ctrl-V` (Windows/Linux) to paste the page.

The pasted page includes all widgets from the original page. All datasets used by the page are created as new datasets in the target dashboard, ensuring the page functions independently.

### Hide a page in published dashboards

You can hide a page so that it doesn't appear when the dashboard is published, while keeping it in the dashboard for authors. Use this to keep working pages, draft analysis, or author notes out of the published view without deleting them.

To hide a page from the published dashboard:

1. Click the page title to select it.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the page title.
3. Click **Hide from published dashboard**.

Hidden pages remain visible to authors in the draft dashboard and are excluded when you publish. To show the page again, open the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and click **Show in published dashboard**.

## Keyboard shortcuts

You can use the following keyboard shortcuts when editing dashboards:

| Shortcut | Action |
| --- | --- |
| `Command-Z` (Mac) or `Ctrl-Z` (Windows/Linux) | Undo an action on the canvas |
| `Command-Shift-Z` (Mac) or `Ctrl-Shift-Z` (Windows/Linux) | Redo an action on the canvas |
| `Command-C` (Mac) or `Ctrl-C` (Windows/Linux) | Copy a selected widget or page |
| `Command-V` (Mac) or `Ctrl-V` (Windows/Linux) | Paste a widget or page into the current dashboard or a different dashboard |
| `Delete` key | Delete a selected widget |

To select multiple widgets, hold Command (Mac) or Ctrl (Windows/Linux) and click each widget. When multiple widgets are selected, moving one of them moves the whole selection together as a group.

## Copy and remove widgets

You can copy and paste widgets within a dashboard or between dashboards. After you create a new widget, you can edit it as you would any other widget.

To clone a widget on your draft dashboard canvas:

1. Right-click on a widget.
2. Click **Clone**.

A clone of your widget appears below the original.

To remove a widget, select the widget and press the delete key on your keyboard. Or, right-click on the widget and click **Delete**.

## Row-level security

AI/BI dashboards enforce data access based on the identity of the viewer. When a dashboard is published with **Individual data permissions**, each viewer's Unity Catalog permissions determine which rows they can see. Row filters and column masks applied to the underlying tables in Unity Catalog are automatically enforced per user. No additional configuration is required in the dashboard itself.

When a dashboard is published with **Share data permissions**, all viewers see data through the publisher's permissions, so row-level security based on viewer identity does not apply. See [What are shared data permissions?](<../share/_index.md>) for details on publishing options.

## Download results

You can download datasets as CSV, TSV, or Excel files. You can download visualizations on the canvas as PNG files.

- To open download options from the **Canvas** tab, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the widget.
- To open download options from a **Data** tab, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the dataset.

You can download up to approximately 1GB of results data in CSV and TSV format and up to 1,000,000 rows to an Excel file. The final file download size might be slightly more or less than 1GB, as the 1GB limit is applied to an earlier step than the final file download.
