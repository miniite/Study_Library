---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/text_widgets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/text-widgets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Text widgets

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/text-widgets)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use text widgets to add formatted text, links, and images to your dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/text-widgets](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/text-widgets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Text widgets let you add formatted text, links, and images to your dashboards. Drag a text widget onto the canvas and double-click it to start editing.

![Text widget with formatting toolbar](<../_media/text_widget_editor_5a62d3_0e8a92.png>)

Use the formatting toolbar to style content in the following ways:

- **Text styling**: Adjust block style, font, font weight, font size, and text color, and apply underline. Choose from 20 open source fonts in the font drop-down menu.
- **Alignment**: Align text to the left, center, or right.
- **Insert links**: Click the link icon to open the link editor. Enter the URL and the link text to display in the widget.
- **Insert images**: Click the image icon to open the image editor. Enter a URL or path to your image and, optionally, alt text. See [Image paths and URLs](#add-image) for supported paths and URLs.
- **Insert tables**: Click the table icon to add a table.
- **Clear formatting**: Remove all formatting from the selected text.

You can also use markdown syntax to edit text. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu > **Show markdown** to view the text widget in markdown syntax. For details about basic markdown syntax, see [the Markdown guide](https://www.markdownguide.org/cheat-sheet/#basic-syntax).

Visualization widget titles and descriptions use the same editor, with the exception that they don't support images. See [Format widget titles and descriptions](<visualizations/_index.md>).

The following example demonstrates the formatting capabilities available in text widgets. You can copy this markdown and paste it into a text widget in your own dashboard to see the formatted output.

Markdown example

```markdown
## Q1 2026 Sales Performance

### Overview

This quarter showed **strong growth** across all regions, with _total revenue_ exceeding targets by 15%. The `EMEA` region led with 22% growth year-over-year.

### Regional Performance

| Region        | Revenue | Growth | Status      |
| :------------ | :------ | :----- | :---------- |
| North America | $2.4M   | +12%   | ✅ On Track |
| EMEA          | $1.8M   | +22%   | ✅ On Track |
| APAC          | $1.2M   | +8%    | ⚠️ Monitor  |

### Key Highlights

- **Product launches**: Successfully launched 3 new features in March
- **Customer acquisition**: Added 450 new enterprise customers
- **Retention rate**: Maintained 95% customer retention
- **Market expansion**: Entered 2 new geographic markets

### Next Steps

Review the detailed breakdown in the [Sales Analysis Dashboard](#) and explore customer feedback in the [Customer Insights Report](#).

---

_Last updated: March 31, 2026_
```

This example demonstrates various formatting options including headings, styled text, tables, lists, and links. Customize the markdown to match your dashboard content. The formatted output appears in your dashboard as shown:

![Text widget example in a dashboard.](<../_media/text_widget_eac07c_8bf1f0.png>)

## Image paths and URLs

Use one of the following methods to specify a URL or volume path for an image.

### Use a Volume path

Use the following format, replacing the placeholders with your Azure Databricks instance name and the path to the image in your Volume:

```
https://<databricks-instance>/ajax-api/2.0/fs/files/<Volumes/path/to/image>
```

Your instance name is in the first part of the URL that appears when you log in to your Azure Databricks deployment. Some deployments include a workspace ID. Do not include the workspace ID when constructing the path. To learn more, see [Workspace instance names, URLs, and IDs](<../05_Workspace_UI/workspace_details.md#workspace-url>).

To find the Volume path:

1. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar to open Catalog Explorer.
2. Click the image file in the schema browser.
3. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to the file name, then click **Copy Path**.

See [What are Unity Catalog volumes?](<../06_Data_guides/volumes/_index.md>) to learn more about storing data in Volumes.

Note

Regardless of whether your dashboard is published with shared or individual data permissions, you must explicitly grant users access to image files stored on Azure Databricks. Use Catalog Explorer to check, grant, and revoke permissions on the image files that you want to include. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar to open the Catalog Explorer UI.

### Use a publicly hosted image

For publicly hosted images, insert the public URL that points to the image.
