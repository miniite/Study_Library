---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/teams_subscriptions/03_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Microsoft Teams notifications - Troubleshooting

[← Step 2: Configure the notification destination in Azure Databricks](<02_Step_2_Configure_the_notification.md>) · [overview ↑](<_index.md>) · section 3/3 of [Configure Microsoft Teams notifications](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to configure Microsoft Teams notifications for AI/BI dashboard subscriptions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/teams-subscriptions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following to troubleshoot common errors with Microsoft Teams notifications.

### Missing PDF attachment

If the Teams notification appears without a PDF attachment, verify that:

- The **Application (client) ID** is correctly configured in the notification destination
- The auth secret is valid and has not expired
- The app has been granted the required `Files.Read.All` and `Sites.ReadWrite.All` permissions in Microsoft Entra ID
- Admin consent has been granted for the API permissions

### Notification not appearing

If notifications do not appear in your Teams channel:

- Verify the webhook URL is correct and matches the destination channel
- Verify the auth secret uses the client secret value from Microsoft Entra ID and not the secret ID
- Check that the Teams app for the bot has been added to the destination channel
- Ensure the channel URL is correct
- Verify the tenant ID matches your Microsoft organization
- Confirm the schedule is active and not paused

## Next steps

- Subscribe Teams channels to dashboard schedules. See [Subscribe a Slack or Microsoft Teams channel](<../schedule_subscribe/_index.md>)
- Configure Slack notification destinations. See [Configure Slack notifications](<../slack_subscriptions.md>)
- Configure email notification destinations. See [Manage notification destinations](<../../25_Administration/notification_destinations/_index.md>)
