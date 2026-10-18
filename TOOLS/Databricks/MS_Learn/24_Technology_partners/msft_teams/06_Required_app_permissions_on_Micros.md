---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/06_Required_app_permissions_on_Micros"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Required app permissions on Microsoft

[← Monitor usage with audit logs](<05_Monitor_usage_with_audit_logs.md>) · [Troubleshooting →](<07_Troubleshooting.md>) · section 6/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you install the Databricks Genie app in Microsoft Teams, it requests the following permissions. **Entra ID** permissions are tenant-wide Microsoft Graph permissions that a Microsoft 365 admin consents to for your organization. **Resource-specific** permissions are Teams resource-specific consent (RSC) permissions that apply only to the chat, channel, or team where the app is installed.

For more information about these permissions, see [Resource-specific consent](https://learn.microsoft.com/en-us/microsoftteams/platform/graph-api/rsc/resource-specific-consent) and [Graph permissions](https://learn.microsoft.com/en-us/graph/permissions-reference) in the Microsoft documentation.

Note

The `User.ReadBasic.All` permission is no longer used. The app now uses delegated permissions instead. Until Azure Databricks finishes removing it as a required permission, you might still see it requested during installation. Approve the request if you're prompted.

| Permission | Description | Type |
| --- | --- | --- |
| `offline_access` | Maintain access to data you have granted it access to. | Entra ID |
| `User.Read` | Sign in and read the user profile. | Entra ID |
| `User.ReadBasic.All` | Read all users' basic profiles. | Entra ID |
| `ChatMessage.Read.Chat` | Read the messages in this chat. | Resource-specific |
| `ChatMessage.Send.Chat` | Send messages to this chat. | Resource-specific |
| `TeamsActivity.Send.Chat` | Create new notifications in the teamwork activity feeds of users in this chat. | Resource-specific |
| `TeamsActivity.Send.User` | Send activity feed notifications to this user. | Resource-specific |
| `ChannelMember.Read.Group` | Read the members of channels of a team. | Resource-specific |
| `ChannelMessage.Read.Group` | Read this team's channel messages. | Resource-specific |
| `ChannelSettings.Read.Group` | Read this team's channel names, descriptions, and settings. | Resource-specific |
