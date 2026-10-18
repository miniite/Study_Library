---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/02_Use_the_Databricks_Genie_app_in_Mi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Use the Databricks Genie app in Microsoft Teams

[← Prerequisites](<01_Prerequisites.md>) · [Configuration levels and overrides →](<03_Configuration_levels_and_overrides.md>) · section 2/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the Databricks Genie app in Microsoft Teams through direct messages or in channel conversations on your Microsoft Teams workspace, or from [Microsoft 365 Copilot](<../msft_m365_copilot.md>).

### Direct message

To directly message the Databricks Genie app in Microsoft Teams:

1. In Microsoft Teams, click **Apps** in the left sidebar and open the Databricks Genie app in Microsoft Teams.
2. Enter your question.
3. If you are not signed in, the Databricks Genie app in Microsoft Teams prompts you to sign in:

   1. Click **Configure**.
   2. Specify your **Workspace URL**. To find your workspace URL, see [Workspace instance names, URLs, and IDs](<../../05_Workspace_UI/workspace_details.md#workspace-url>).
   3. Click **Continue** to log in to your Azure Databricks account.
4. Your question is routed to the most appropriate Genie Agent and returns an answer with sources and suggested follow-up prompts.

To start a new conversation in a direct message, send `newchat`. This clears the current conversation context so that your next message starts a new Genie conversation. Your existing Microsoft Teams messages are not deleted.

To configure the workspace and Genie scope for all subsequent direct message conversations, open the Databricks Genie app in the Microsoft Teams home page and adjust the settings.

### Upload files

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To access it, a workspace admin must enable the **Genie One File Upload** preview from the workspace [Previews page](<../../25_Administration/manage_previews.md>).

In a direct message, you can attach up to five PDF, Word, or CSV files of 20 MiB or smaller to a message, and Genie uses them as context when it answers. File upload is not available in channels, group chats, or Microsoft 365 Copilot.

Microsoft Teams stores files that you attach in a chat in your OneDrive for Business, so your Microsoft Teams account must have OneDrive for Business to upload files.

To upload files:

1. In a direct message with the Databricks Genie app in Microsoft Teams, attach up to five files to your message.
2. Optionally, enter a question about the files.
3. Send the message.

If your message includes a question, Genie uploads the files and then answers the question using them. If you send files without a question, Genie uploads them and confirms when they are ready. You can then ask questions about the files.

Uploaded files stay available for follow-up questions in the current conversation. After you send `newchat`, attach the files again to use them in the new conversation.

If you attach more than five files, Genie uploads the first five and lists the files it skipped. If a file can't be uploaded, Genie lists it with the reason. As long as at least one file uploads, Genie still answers your question.

If Genie replies that Azure Databricks couldn't authorize the upload, ask a workspace admin to confirm that the **Genie One File Upload** preview is enabled for your workspace.

### Save documents as PDFs

When Genie drafts a document in a direct message, the Databricks Genie app in Microsoft Teams offers the document as a PDF on a file card. To learn how to ask Genie to draft a document, see [Documents in Genie One](<../../11_Genie/documents.md>).

To save the PDF to your OneDrive, click **Allow** on the file card. The app replaces the card with the PDF in the chat. To dismiss the offer, click **Decline**.

To save PDFs, you need OneDrive and version 1.0.17 and above of the Databricks Genie app in Microsoft Teams. If clicking **Allow** fails because OneDrive is disabled for your account, open the document in Genie One instead.

- The PDF is named after the document's title.
- If a response includes more than one document, the app offers only the first one.
- The offer expires 15 minutes after the app posts it. If PDF delivery is busy or can't start, the card asks you to click **Allow** again. Do so before the offer expires. To get a PDF after the offer expires, ask Genie to generate the document again.
- PDFs larger than 20 MiB can't be saved. Open the document in Genie One instead.

### Channel conversation

You can add the Databricks Genie app in Microsoft Teams to a channel. Using `config`, channel owners can configure settings for all members of a channel and individual users can configure personal settings. Channel owner configurations override personal configurations.

To configure the Databricks Genie app in Microsoft Teams in a channel:

1. In the desired channel, type `@Databricks Genie`.
2. If prompted, add the Databricks Genie app in Microsoft Teams to the channel.
3. Type `config`.
4. Select the connected workspace, the message visibility, and the Genie scope (Genie One or a specific Genie Agent).

   If no Genie Agent is pinned, the channel defaults to Genie One.
5. After configuration, all `@Databricks Genie` mentions in the channel route to the configured agent and workspace.

### Visualizations

When a Genie response includes a visualization, the chart appears as an image in the reply.

Visualizations are not shown when message visibility is set to private, because private messages are visible only to the user who asked.
