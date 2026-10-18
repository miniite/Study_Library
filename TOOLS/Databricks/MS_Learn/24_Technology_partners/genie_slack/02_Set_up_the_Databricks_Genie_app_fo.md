---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/02_Set_up_the_Databricks_Genie_app_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Set up the Databricks Genie app for Slack

[← Prerequisites](<01_Prerequisites.md>) · [Use the Databricks Genie app for Slack →](<03_Use_the_Databricks_Genie_app_for_S.md>) · section 2/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the Databricks Genie app for Slack is installed by an admin on your Slack workspace, users have two options to set up the Databricks Genie app for Slack:

### From a channel

1. Open a channel and send a `@Genie` message.
2. You are prompted to log in to your Azure Databricks workspace.
   - Choose from **Recent workspaces**, which lists the Azure Databricks workspaces most recently accessed by users in your Slack workspace, or click **Use account selector** to sign in to your Azure Databricks account. If no one in your Slack workspace has signed in to a Azure Databricks workspace yet, enter your [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) instead.
3. After you log in, you can start using the Databricks Genie app for Slack.

### From the App Home

1. In Slack, find and open the **Databricks** App under **Apps** in the left sidebar. Click the **Home** tab.
2. Click **Connect to Databricks**.
3. You are prompted to log in to your Azure Databricks workspace.
   - Choose from **Recent workspaces**, which lists the Azure Databricks workspaces most recently accessed by users in your Slack workspace, or click **Use account selector** to sign in to your Azure Databricks account. If no one in your Slack workspace has signed in to a Azure Databricks workspace yet, enter your [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) instead.
4. (Optional) Pin a specific Genie Agent to a channel for consistent, use-case-specific answers. Select a specific Genie Agent for all of your 1:1 conversations by selecting it under Genie scope and clicking **Update Genie Agent**.
