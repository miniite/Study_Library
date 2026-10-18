---
id: "TOOLS/Databricks/MS_Learn/11_Genie/genie_one/02_Interact_with_data_assets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Genie One - Interact with data assets

[← Open Genie One](<01_Open_Genie_One.md>) · [Account-level Genie One data handling and processing →](<03_Account_level_Genie_One_data_handl.md>) · section 2/3 of [Use Genie One](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Genie One is the simplified Azure Databricks UI for business users to view AI/BI dashboards, ask questions in natural language, and run Azure Databricks Apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/](https://learn.microsoft.com/en-us/azure/databricks/genie-one/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can only interact with data assets that have been shared with you. See [Data governance](<../consumers.md#governance>). Click an asset to open and interact with it. To mark an asset as a favorite, click the star icon next to the asset's name. Favorite assets can be filtered in listing pages.

### Search bar

Use the search bar to find assets or ask data questions in natural language:

- **Search:** Find assets that have been shared with you by name.
- **Ask:** When **Ask** is turned on, you can use the search bar to interact with Genie.

  If [chat](<../chat/_index.md>) is not enabled, click **Ask** in the search bar and select a Genie Agent. The search bar connects to that space and interprets your question using Genie Code.

### Chat

Chat in Genie One is a unified, full-screen interface for asking data questions in natural language. Chat searches across existing dashboards, queries, and Genie Agents to answer your questions. You can also connect external data sources such as Google Drive or SharePoint to give chat access to your company documents. See [Chat in Genie One](<../chat/_index.md>).

### For you

The **For you** section on the Genie One home page shows personalized asset recommendations based on your activity and the activity of other users in your workspace, including:

- **Recently opened**: Assets you have opened recently.
- **Favorites**: Assets you have marked with a star.
- **Recently shared**: Assets that have been shared with you recently.
- **Trending**: Assets that are popular among similar users in the workspace.

![For you recommendations in Genie](<../../_media/for_you_c185df_b875b8.png>)

### Domains

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

In the sidebar, click **Domains** to browse assets organized by domain. Domains group assets by business context, making it easier to find data relevant to your work without navigating catalog hierarchies. Click a domain card to view the assets it contains. See [Discover page](<../../06_Data_guides/discover_page/_index.md>).

### Scheduled tasks

Click **Scheduled tasks** in the left sidebar to create and manage scheduled chat tasks. See [Chat in Genie One](<../chat/_index.md>).

### Documents

Ask Genie to draft a shareable document from any chat conversation. See [Documents in Genie One](<../documents.md>).

### Listing pages

When you search from the Genie One home page, the results open in a listing page. Listing pages show the assets that have been shared with you and provide options to filter and browse them.

![Genie listing page filters](<../../_media/listing_page_f6ffc2_193900.png>)

You can use the filter buttons under the search bar. To see all filtering options, click ![Environment icon.](<../../_media/slidersicon_6a6c6b_48efa1.svg>) on the left. This opens a menu with the following categories:

- **Type**: Click a radio button to view only dashboards or Genie Agents. **Clear** the button to show both asset types.
- **Owner**: Use the owner filter to search for an asset by their Databricks user ID.
- **Status**: Use the checkboxes to show only assets that have been marked as **Certified** or you have marked as a **Favorite**.
- **Domains**: Use the domain filter to show only assets that belong to a specific domain. Domains group assets by governed tags, helping you browse data by business context. See [Discover page](<../../06_Data_guides/discover_page/_index.md>).
- **Last modified**: Use the radio buttons to select assets that have been modified within the selected window.

On the right, click **Relevance** to change the sort order and page appearance.

- **Sort by**: Choose **Relevance** to intelligently sort assets by what is most relevant to you. Choose **Name** to show the listings by name in alphabetical order.
- **View as**: Click **List** to show a list of assets. Click **Grid** to show assets with a thumbnail preview.

### Open assets

When you click an asset, it opens in the familiar experience for that object (for example, a dashboard).

- If you have viewing rights only, the asset opens within Genie One.
- If you have authoring privileges, click **Edit draft** to edit the asset in the Analytics and AI workspace UI.

![Dashboard in Databricks one](<../../_media/consume_dashboard_7e470b_68c061.png>)

This applies to Genie Agents as well. If you have viewing rights only, a Genie Agent opens as a chat within Genie One. If you have authoring privileges, click **Edit draft** to edit the agent in the Analytics and AI workspace UI.

### Open tables

You can open Unity Catalog tables directly in Genie without navigating to Catalog Explorer. How a table opens depends on where you open it from:

- **From chat**: Opening a table from a chat conversation keeps you in the conversation. The table opens next to your chat, where you can view its overview details, columns, and sample data.
- **From Discover**: Opening a table from Discover shows a full-page, catalog-style view optimized for Genie.

When you open a table from Discover, you can also:

- **Ask Genie**: Click **Ask Genie** to start a chat about the table.
- **Request access**: If you have browse access only, request access to the table from the table view.
