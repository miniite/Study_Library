---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/manage/05_Bookmarks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author dashboards - Bookmarks

[← Create multi-page reports](<04_Create_multi_page_reports.md>) · [overview ↑](<_index.md>) · section 5/5 of [Author dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn the basics of creating, viewing, organizing, and managing dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bookmarks let dashboard editors save named filter combinations as shared bookmarks that all dashboard viewers can apply with a single click.

A dashboard can have up to 10 shared bookmarks. To create, publish, and delete shared bookmarks, you must have at least CAN EDIT access on the dashboard.

### Save a shared bookmark

1. Open the dashboard in draft mode and apply the filters you want to capture.
2. Click the ![Bookmark icon.](<../../_media/bookmarkicon_36837a_120f6f.svg>) bookmark icon in the upper right of the draft dashboard.
3. Click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) to add a bookmark.
4. Double click **Unnamed bookmark** and add a name.

The bookmark is saved and visible to all users with access to the published dashboard. Viewers click a bookmark to load its filter state, then click **Apply**.

### Edit a shared bookmark

1. In draft mode, click the ![Bookmark icon.](<../../_media/bookmarkicon_36837a_120f6f.svg>) bookmark icon.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the bookmark you want to edit.
3. Select **Update to current filter selections** to save the current filter state to the bookmark.
4. Select **Rename** to rename the bookmark.

### Delete a shared bookmark

1. In draft mode, click the bookmark icon.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the bookmark you want to remove.
3. Click **Delete**.

Viewers cannot delete shared bookmarks.

## Delete a dashboard

To delete a dashboard:

1. Open the draft dashboard.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the upper-right corner of the dashboard.
3. Click **File actions** > **Move to trash**.

Contents of the Trash folder are automatically deleted permanently after *30 days*. To restore an object from the trash, see [Restore an object](<../../05_Workspace_UI/workspace_objects.md#restore-object>).

You can also organize and delete dashboards from their location in the workspace folder. See [Delete an object](<../../05_Workspace_UI/workspace_objects.md#delete-object>).
