---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/themes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/themes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage AI/BI dashboard workspace themes

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/themes)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, update, and delete a workspace theme so all AI/BI dashboards in your Databricks workspace share consistent colors, fonts, and layout.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/themes](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/themes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admins can set a default theme for AI/BI dashboards to keep colors, fonts, and layout consistent across an organization. Creating, updating, and deleting the workspace theme affects new and existing dashboards differently. To apply a workspace theme to an individual dashboard, see [Apply a workspace theme](<settings.md#workspace-theme>).

## Workspace theme overview

As a workspace admin, you can define a default theme for AI/BI dashboards in your workspace. Only workspace admins can create, update, or delete it.

A workspace theme includes:

- [Fonts](#fonts): family, color, size, weight, and case, per text category
- [Canvas](#canvas): background color
- [Widget](#widget): background, border, selection color, corner radius, padding, margin, shadow, and title alignment
- [Visualization](#visualization): axis and grid line colors
- [Textbox](#textbox): vertical alignment
- [Color palette](#color-palette-tab): continuous gradient and categorical colors

New dashboards use the workspace theme by default. Authors can select another preset theme, create a custom theme, or edit the workspace theme, which converts it to a custom theme for that dashboard.

![Dashboard workspace themes preview.](<../_media/workspace_theme_a640c3_968203.png>)

## Theme lifecycle and dashboard impact

Understanding how workspace theme changes affect existing dashboards helps you manage theme updates without disrupting published content.

### New dashboards

All new dashboards automatically inherit the workspace theme if one is configured. If no workspace theme exists, new dashboards use the default Azure Databricks theme.

### Existing dashboards

Existing dashboards can opt in to the workspace theme through the [theme settings](<settings.md#custom-theme>). When a dashboard author applies the workspace theme, the dashboard receives a snapshot of the current theme configuration.

### Theme updates

When you update the workspace theme, existing dashboards that previously applied the workspace theme aren't automatically updated. Instead, they retain the version of the theme they had when it was last applied. This prevents unexpected visual changes to published dashboards.

Dashboard authors manually reapply the updated workspace theme to adopt the new settings.

### Theme deletion

When you delete the workspace theme, existing dashboards that use it aren't affected. They automatically retain the theme as a custom theme to ensure published dashboards maintain their appearance.

## Create or update the workspace theme

To create or update the workspace theme:

1. Click your username in the top bar and select **Settings**.
2. Select **Appearance** > **AI/BI** > **Theme**.

   - If no theme exists, the button appears as **Add**.
   - If a theme exists, the button appears as **Edit**.
3. Click the button to open the full-page theme editor.
4. Use the **Preview colors in** toggle to preview your changes in **Light mode** or **Dark mode**.
5. Customize settings across the **Interface** and **Color palette** tabs. See [Theme settings reference](#theme-settings-reference) for what each setting does.
6. Click **Save** to apply the workspace theme.

New dashboards automatically inherit the saved theme. See [Theme lifecycle and dashboard impact](#lifecycle) for how updates affect existing dashboards.

## Delete the workspace theme

To delete the workspace theme:

1. Click your username in the top bar and select **Settings**.
2. Select **Appearance** > **AI/BI** > **Theme**.
3. Click **Edit** to open the theme editor.
4. Click **Delete** or the delete option in the editor.
5. In the confirmation dialog, click **Remove** to confirm deletion.

New dashboards default to the Azure Databricks theme. See [Theme deletion](#theme-deletion) for how this affects existing dashboards.

## Theme settings reference

The theme editor is organized into two tabs.

### Interface tab

To adjust the following settings, select the **Interface** tab in the theme editor.

#### Canvas

Control the appearance of the dashboard canvas, the area behind all widgets.

| Setting | Description |
| --- | --- |
| Background | Set the dashboard canvas background color. |

#### Widget

Control the appearance and spacing of individual widgets.

| Setting | Description |
| --- | --- |
| Background | Set the widget background color. |
| Border | Set the widget border color, or select **Auto**. |
| Selection | Set the highlight color for selected elements. |
| Corner radius | Adjust the corner radius of widgets. |
| Padding | Adjust the inner spacing of widgets. |
| Margin | Adjust the outer spacing between widgets. |
| Shadow | Adjust the widget drop shadow intensity. |
| Title alignment | Choose left, center, or right alignment for widget titles. |

#### Fonts

Configure font properties for each text category. Select a tab to apply settings to that element type: **Default**, **Title**, **Description**, **Field title**, or **Field value**.

| Setting | Description |
| --- | --- |
| Family | Choose a font family, or select **Auto** to use the default. To use a locally installed font, select **Use local font** and enter the font name exactly as it is installed on the viewer's machine (for example, `Arial` or `Times New Roman`). If the font is not available on the viewer's machine, the dashboard falls back to the Azure Databricks default font. |
| Case | Set the text case transformation, or select **None** to leave text as-is. |
| Size | Adjust the font size, or select **Auto** to use the default. |
| Weight | Set the font weight, or select **Auto** to use the default. |
| Color | Set the font color. |

#### Visualization

Set the axis and grid line colors used in chart visualizations.

| Setting | Description |
| --- | --- |
| Axis color | Set the axis line color, or select **Auto**. |
| Grid color | Set the grid line color, or select **Auto**. |

#### Textbox

Control how content is aligned within text widgets.

| Setting | Description |
| --- | --- |
| Vertical alignment | Choose top, middle, or bottom alignment for text widget content. |

### Color palette tab

To adjust the following settings, select the **Color palette** tab in the theme editor.

| Setting | Description |
| --- | --- |
| Continuous gradient | Choose the gradient style for continuous color scales, or select **Auto**. |
| Categorical colors | Define the ordered list of colors used for categorical data series. Click Plus icon. to add a color or Dash icon. to remove one. |
| Color mappings | Assign a specific color to a value so it appears consistently across every widget on the dashboard. See [Consistent colors across widgets](<visualizations/_index.md>). |

## Manage themes using the Settings API

Manage workspace themes programmatically using the Settings API. The API supports retrieving, updating, and deleting workspace themes.

For more information, see the [Settings API reference](https://docs.databricks.com/api/workspace/settings).

## What's next

- [Apply a workspace theme](<settings.md#workspace-theme>)
- [Theme settings](<settings.md#custom-theme>)
- [Consistent colors across widgets](<visualizations/_index.md>)
