---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/navigate_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/navigate-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Navigate the Analytics and AI workspace UI

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/workspace/navigate-workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Find your way around the Databricks workspace UI: the homepage, sidebar, + New menu, search, user and admin settings, workspace switching, language, and theme.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/navigate-workspace](https://learn.microsoft.com/en-us/azure/databricks/workspace/navigate-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Analytics and AI workspace UI is where you author and access all of your Azure Databricks objects. The homepage, sidebar, **+ New** menu, and search bar get you to notebooks, queries, dashboards, jobs, and tables, and the **Settings** menu holds your personal preferences, including workspace language and theme.

You can manage workspace assets and settings using the workspace UI, the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), and the [Workspace API](https://docs.databricks.com/api/workspace/introduction). Most of the articles in the Azure Databricks documentation focus on performing tasks using the Analytics and AI workspace UI.

## Homepage

The following sections of the workspace homepage provide shortcuts to common tasks and workspace objects to help you onboard to and navigate Databricks:

**Ask Genie**

Ask Genie is the first section on the workspace homepage. It gives you quick access to three modes:

- **Ask**: Ask data questions in natural language. Genie routes your question to the most relevant Genie Agent.
- **Search**: Search for workspace objects such as dashboards, notebooks, and queries.
- **Genie Code**: Start a Genie Code conversation to author dashboards and analyze data using natural language.

![Ask Genie on the workspace homepage.](<../_media/homepage_search_930e12_065b4d.png>)

**Suggested**

This section displays workspace objects recommended based on your activity.

**Favorited**

This section displays objects you have marked as favorites.

**Popular**

This section displays objects with the most user interactions in the last 30 days across product areas, including notebooks, queries, dashboards, and alerts.

**Mosaic AI**

This section provides quick access to AI-related assets and features.

**What's new**

This section highlights recently released features and updates in Azure Databricks.

## Sidebar

The following common categories are visible at the top of the sidebar:

- ![Notebook icon.](<../_media/notebookicon_17a6eb_3395a3.svg>) Workspace
- ![Clock icon.](<../_media/clockicon_e33a8d_0bf4e8.svg>) Recents
- ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) Catalog
- ![Workflows icon.](<../_media/workflowsicon_678b2d_cc3b6a.svg>) Jobs & Pipelines
- ![Cloud icon.](<../_media/cloudicon_a54a8c_0b964b.svg>) Compute
- ![Compass icon.](<../_media/compassicon_d383bb_854861.svg>) Discover
- ![Storefront icon.](<../_media/storefronticon_4fde3e_8297d8.svg>) Marketplace

Note

There is a lock icon next to items that require an entitlement you aren't assigned.

The features in the following sections are also always visible in the sidebar, grouped by product area:

### SQL

- ![Query editor icon.](<../_media/queryeditoricon_7b1289_8a2828.svg>) SQL Editor
- ![Query icon.](<../_media/queryicon_8fa8bb_c91d7f.svg>) Queries
- ![Dashboard icon.](<../_media/dashboardicon_57dc7a_544caa.svg>) Dashboards
- ![Sparkle rectangle icon.](<../_media/sparklerectangleicon_0eb84f_4545a1.svg>) Genie Agents
- ![Notification icon.](<../_media/notificationicon_ca98a4_da821d.svg>) Alerts
- ![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) Query History
- ![Cloud database icon.](<../_media/clouddatabaseicon_fff373_64aafe.svg>) SQL Warehouses

### Data Engineering

- ![Checklist icon.](<../_media/checklisticon_c5389e_3ab4b4.svg>) Runs
- ![Ingestion icon.](<../_media/ingestionicon_e76b5a_6a9ca2.svg>) Data Ingestion

### AI/ML

- ![AI Playground icon.](<../_media/sparkledoubleicon_2c5f38_2f6b19.svg>) Playground
- ![Agents icon.](<../_media/usersparkleicon_196f77_22ed8d.svg>) Agents
- ![Workspaces icon.](<../_media/workspacesicon_8bef17_e1e34b.svg>) AI Gateway
- ![Beaker icon.](<../_media/beakericon_ba7428_36fcca.svg>) Experiments
- ![Layer icon.](<../_media/layericon_f3d16c_b3177b.svg>) Features
- ![Models icon.](<../_media/modelsicon_58df1d_668023.svg>) Models
- ![Cloud model icon.](<../_media/cloudmodelicon_467e16_1b6d44.svg>) Serving

## + New menu

Click **+ New** to complete the following tasks:

- Create workspace objects such as notebooks, queries, repos, dashboards, alerts, jobs, pipelines, experiments, models, and serving endpoints.
- Create compute resources such as clusters, SQL warehouses, and ML endpoints.
- Upload CSV or TSV files to Delta Lake using the **Create or modify table from file upload** page or load data from various data sources using the add data UI.

## Search

Use the top bar to search for workspace objects such as notebooks, queries, dashboards, alerts, files, folders, libraries, tables registered in Unity Catalog, jobs, and repos in a single place. You can also access recently viewed objects in the search bar. For more information about search features, see [Search for workspace objects](<search/_index.md>).

## Workspace admin and user settings

Workspace admin and workspace user settings are unified across product areas. SQL settings are combined with general settings to create a unified experience for admin and non-admin users.

All workspace admin settings are now accessed from **Settings**.

All workspace user settings are now accessed from **Settings**.

- The **Password** setting is on the **Profile** tab.
- **SQL query snippets** (**Settings** > **Developer**) is visible to users with the Databricks SQL access entitlement.

## Switch to a different workspace

If you have access to more than one workspace in the same account, you can quickly switch among them.

1. Click the workspace name in the top bar of the Azure Databricks workspace.
2. Select a workspace from the drop-down to switch to it.

## Switch between spaces

The editor uses spaces to organize your tabs, file browser, and search per project. To switch between your spaces, open the spaces list in the editor sidebar. See [Organize your work with spaces](<../20_Notebooks/spaces.md>).

## Change the workspace language settings

The workspace is available in multiple languages. To change the workspace language, click your username in the top navigation bar, select **Settings** and go to the **Preferences** tab.

## Change the workspace theme

The workspace is available in a light and a dark theme. The theme you select applies to the entire workspace UI.

1. Click your username in the top navigation bar, then select **Settings**.
2. On the **Preferences** tab, under **Appearance**, select an **Interface theme**: **Prefer light**, **Prefer dark**, or **Use system default settings**.

You can also set the theme from a notebook by selecting **View > Workspace theme**. See [View notebooks in dark mode](<../20_Notebooks/notebook_ui.md#dark-mode>).

## Get help

This section describes the in-product help experience.

Click ![Help Icon](<../_media/in_product_help_icon_c9ef0f_8bc9a5.png>) in the top bar of the workspace to access the in-product help experience ([Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)). In-product help provides the following resources:

- **Send Feedback**: Use the feedback form to submit product feedback from your workspace. See [Submit product feedback](https://learn.microsoft.com/en-us/azure/databricks/resources/ideas).
- **Help Center**: Search across Azure Databricks documentation, Azure Databricks Knowledge Base articles, Apache Spark documentation, training courses, and Azure Databricks forums, or submit a help ticket.
- If an account admin has completed the following steps to enable third-party services for AI assistive features, you can enter a question in the text box for the AI chatbot.

  1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
  2. Click **Settings** ![Settings icon](<../_media/settings_icon_4fbc28_e1b397.png>).
  3. Click the **Features** tab.
  4. Toggle **Enable Azure AI services-powered features** to **Enable for all**.

  The AI chatbot is intended to help quickly answer questions that can be answered with Databricks documentation and knowledge bases. Its answers are based on documentation that the AI can find related to the question. If it cannot find documentation related to the user question, it declines to answer. Results include a link to any documentation used to answer the question. The AI is new so mistakes are possible. Make sure to check the facts with the linked documentation, and share feedback.

## Managing files and folders

For detailed information about managing files and folders in the workspace browser, see [Workspace browser and file management](<workspace_browser.md>).
