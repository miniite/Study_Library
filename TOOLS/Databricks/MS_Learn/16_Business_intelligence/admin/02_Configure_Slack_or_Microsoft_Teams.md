---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/admin/02_Configure_Slack_or_Microsoft_Teams"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI administration guide - Configure Slack or Microsoft Teams notifications

[← Manage dashboard and Genie access](<01_Manage_dashboard_and_Genie_access.md>) · [overview ↑](<_index.md>) · section 2/2 of [AI/BI administration guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn about available settings and controls for sharing and accessing AI/BI products.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/](https://learn.microsoft.com/en-us/azure/databricks/ai-bi/admin/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dashboard editors can add Slack and Microsoft Teams channels as subscribers to a schedule. Before users can subscribe Slack or Microsoft Teams channels to dashboard schedules, configure Slack or Microsoft Teams notification destinations as a workspace admin.

Slack and Teams subscriptions deliver dashboard snapshots that include:

- A PNG image snapshot of the dashboard visible directly in the channel
- A direct link to open the dashboard in Azure Databricks
- A PDF snapshot attachment in the message thread

For step-by-step instructions on creating an app, configuring OAuth permissions, and setting up notification destinations for dashboard subscriptions, see [Configure Slack notifications](<../slack_subscriptions.md>) for Slack destinations, and [Configure Microsoft Teams notifications](<../teams_subscriptions/_index.md>) for Microsoft Teams destinations.

## Download controls

Workspace admins can adjust their security settings to prevent users from downloading dashboard and Genie Agent results using the following steps:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. In the **Settings** sidebar, click **Security**.
3. Turn the **SQL results download** option off.

## Transfer ownership of a dashboard

Workspace admins can transfer ownership of a dashboard to a different user or service principal.

1. Go to the list of dashboards. Click a dashboard name to edit it.
2. Click **Share**.
3. Click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) icon at the top-right of the **Sharing** dialog.
   ![Share dialog with gear icon](<../../_media/lakeview_transfer_owner_5b1282_251b35.png>)
4. Start typing a name to search for and select the new owner. You can select a user or a service principal.
5. Click **Confirm**.

The new owner appears in the **Sharing** dialog with CAN MANAGE permissions. To view dashboards listed by owner, go to the list of available dashboards by clicking ![Dashboards Icon](<../../_media/dashboards_icon_fd6c9c_22cb8b.png>) **Dashboards**.

## Monitor AI/BI activity

Warning

Due to an outage, some dashboard audit logs might be missing for the period October 16, 2025 – November 19, 2025.

Admins can monitor the activity on dashboards and Genie Agents using audit logs. See [AI/BI dashboard events](<../../25_Administration/audit_logs_05dc40/_index.md>) and [Genie Agent events](<../../25_Administration/audit_logs_05dc40/_index.md>). For code examples that demonstrate how to access audit log information to answer common questions, see [Monitor Genie Agents usage with audit logs and alerts](<../../11_Genie/audit.md>).
