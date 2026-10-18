---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Limitations

[← Troubleshooting](<07_Troubleshooting.md>) · [overview ↑](<_index.md>) · section 8/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- You cannot specify which compute (SQL warehouse) the Databricks Genie app in Microsoft Teams uses. Azure Databricks automatically selects a SQL warehouse that the user is authorized to access.
- When a specific Genie Agent is pinned as the Genie scope, Genie One might rewrite the question before it reaches the pinned agent.
- Feedback (thumbs up or thumbs down) is always sent to Genie One, even when a specific Genie Agent is pinned.
- PrivateLink is not supported.
- File upload is supported only in direct messages. In channels, group chats, and Microsoft 365 Copilot, Genie doesn't answer a message that includes attachments. Instead, it replies that uploads work only in a direct message.
- File upload supports only PDF, Word (`.docx`), and CSV files of 20 MiB or smaller, up to five files per message.
- Saving documents as PDFs is available only in direct messages. Genie doesn't offer PDFs in channels, group chats, or Microsoft 365 Copilot. OneDrive and version 1.0.17 and above of the Databricks Genie app in Microsoft Teams are required. PDFs larger than 20 MiB can't be saved.
- Triggering actions in Azure Databricks from Teams is not supported.

## Additional resources

- [Use Genie One](<../../11_Genie/genie_one/_index.md>)
- [Chat in Genie One](<../../11_Genie/chat/_index.md>)
- [Slack and Microsoft Teams Genie app destinations](<../../25_Administration/notification_destinations/_index.md>)
- For support, see the [Databricks help center](https://help.databricks.com).
