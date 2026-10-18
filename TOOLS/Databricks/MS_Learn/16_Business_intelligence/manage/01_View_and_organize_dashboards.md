---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/manage/01_View_and_organize_dashboards"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author dashboards - View and organize dashboards

[← overview](<_index.md>) · [Create a new dashboard →](<02_Create_a_new_dashboard.md>) · section 1/5 of [Author dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn the basics of creating, viewing, organizing, and managing dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can access dashboards from the workspace browser along with other Azure Databricks objects.

- Click ![Workspace Icon](<../../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar to view dashboards from the workspace browser. Dashboards are stored in the `/Workspace/Users/<username>` directory by default. Users can organize dashboards into folders in the workspace browser along with other Azure Databricks objects. See [Workspace browser](<../../05_Workspace_UI/workspace_browser.md>).
- To view the dashboard listing page, click ![Dashboards Icon](<../../_media/dashboards_icon_fd6c9c_22cb8b.png>) **Dashboards** in the sidebar.

  By default, the dashboard listing page shows the dashboards you have access to, sorted in reverse-chronological order. You can filter the list by entering text into the search bar, filtering by last modified within a time period, or filtering by owner.

  You can search across dashboard names, page names, widget titles and descriptions, and dataset names. When using the [workspace search bar](<../../05_Workspace_UI/search/_index.md>), you can also search within dataset queries. Widget titles and descriptions support rich text formatting. See [Format widget titles and descriptions](<../visualizations/_index.md>).
- Click a dashboard title to open it. If the dashboard has been published before, the published version opens. Otherwise, the draft dashboard opens.
