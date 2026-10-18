---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/basic/02_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic dashboard embedding - Examples

[← Generate embed code](<01_Generate_embed_code.md>) · [View an embedded dashboard →](<03_View_an_embedded_dashboard.md>) · section 2/3 of [Basic dashboard embedding](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about basic embedding to control access and manage permissions for embedded dashboards directly from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples include step-by-step guidance for embedding your dashboards in an application. Each set of instructions assumes that you have already copied the embed code outlined in the previous section.

### Embed in Confluence

The generated embed code requires a slight adjustment to meet Confluence's requirements. To embed your dashboard in a Confluence page, complete the following steps:

1. Edit the embed code to include only the generated URL, not the iframe tags or additional markup values.

   Before editing, the embed code includes an iframe HTML tag, a link to your dashboard to use a the source in the iframe, and additional specifications for height, width, and border as shown in the following code snippet. For your dashboard, the example placeholders `<databricks-instance-name>` and `<dashboard-and-workspace-ID>` contain the actual values associated with your workspace and dashboard. They are as follows:

   - Your `<databricks-instance-name>` is the first part of the URL when you log into your workspace. See [Get identifiers for workspace objects](<../../05_Workspace_UI/workspace_details.md>).
   - The `<dashboard-and-workspace-ID>` is the last part of the URL that points to your dashboard. It looks something like: `a4bf23c498752e79f1a2d6b4c9087e31?o=3498561237865447`.

   ```
   <iframe src="https://<databricks-instance-name>/embed/dashboardsv3/<dashboard-and-workspace-ID>" width="100%" height="600" frameborder="0"></iframe>
   ```

   Edit the string so that it includes only the link text as shown in the following example.

   ```
   https://<databricks-instance-name>/embed/dashboardsv3/<dashboard-and-workspace-ID>
   ```
2. Insert an iframe element into your page. To learn how to insert an iframe into your page, see [Confluence's documentation](https://support.atlassian.com/confluence-cloud/docs/insert-the-iframe-macro/).
3. Paste the edited embed URL in the **URL** text field and set the width to 100%.
4. Adjust other settings according to your preference.

![A dashboard embedded in a draft Confluence page.](<../../_media/confluence_embed_8afa26_c1fe5f.png>)

### Embed in Salesforce Knowledge

To embed your dashboard in a Salesforce Knowledge page, complete the following steps:

1. Create a Visualforce page. For instructions, see [Salesforce's documentation](https://help.salesforce.com/s/articleView?id=sf.pages_creating.htm).
2. From the **Page Edit** screen, move your cursor into the **Visualforce Markup** editor.
3. Paste the embed code that you copied between the two `<apex:page></apex:page>` tags.
4. Add two paragraph tags (`<p></p>`) around the embed code.

   The following example uses the placeholder `<dashboard-embed-code>` to demonstrate what your Visualforce markup should look like. Your instance should include the complete embed code that you copied.

   ```
   <apex:page >
   <p><dashboard-embed-code></p>
   </apex:page>
   ```
5. Click **Save** to save your changes.
6. Click **Preview** and confirm that the dashboard renders.
7. Copy the URL of the component preview and create a new iframe component. It should look like the following code snippet. The placeholder `<your-salesforce-domain>` should be replaced with your Salesforce domain.

   ```
   <iframe src="https://<your-salesforce-domain>/apex/<component name>" width="100%" height="600" frameborder="0"></iframe>
   ```
8. Go to the Knowledge page where you want to embed your dashboard.
9. Click **Edit > Add a media component**.
10. Paste the iframe code from the previous step into the **Embed** text field.

### Embed in SharePoint

To embed your dashboard in SharePoint, you might need to add your Azure Databricks URL to the list of allowable sites for embedded content on SharePoint. For instructions, see [Microsoft's documentation](https://support.microsoft.com/office/allow-or-restrict-the-ability-to-embed-content-on-sharepoint-pages-e7baf83f-09d0-4bd1-9058-4aa483ee137b). Then, complete the following steps:

1. Go to the SharePoint page where you want to host your embedded dashboard.
2. Add an **Embed** element to the page.
3. Paste the complete embed code into the **Website address or embed code** field on the right side of the screen.
4. Click away to confirm.

![A dashboard embedded in a draft SharePoint page](<../../_media/sharepoint_embed_65c7e1_604aef.png>)

### Embed a single widget

To embed a single widget from a dashboard, you need the dashboard embed code and the unique identifier of the widget you want to show.

#### Copy the unique identifier

The identifier for a single widget is a combination of a page `name` value and a widget `name` value, separated by a tilda (`~`).

Note

The `name` key appears in the serialized file that defines the dashboard and is not accessible from the Azure Databricks UI. It is separate from the `displayName` value, which defines the page name shown in the UI. See  [Edit a dashboard file](<../import_export.md#edit-file>).

To copy the unique identifier:

1. Open your published dashboard in the Azure Databricks workspace.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu for the widget you want to embed.
3. Click **View fullscreen** or **Copy link to widget**. The URL contains the relevant page and widget `name` values.
4. Copy the search parameter `fullscreenWidget` and everything after the equals sign (`=`).

   The following example shows the last part of the URL for a fullscreen widget:

   ```
   fullscreenWidget=53eadf26~3490f286
   ```

#### Adjust the generated embed code

1. See [Generate embed code](#generate-embed-code) to find the steps for generating the dashboard's embed code.
2. Add `&fullscreenWidget=<ID>` to the embed URL, replacing `<ID>` with the combined `<page-name>~<widget-name>` value.

For example, if your base embed URL is as follows:

```
src="https://<databricks-instance-name>/embed/dashboardsv3/<dashboard-and-workspace-ID>&fullscreenWidget=<ID>"
```

The updated embed URL with the unique identifier should look like the following:

```
src="https://<databricks-instance-name>/embed/dashboardsv3/<dashboard-and-workspace-ID>&fullscreenWidget=53eadf26~82f66691"
```
