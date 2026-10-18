---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/basic/03_View_an_embedded_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Basic dashboard embedding - View an embedded dashboard

[← Examples](<02_Examples.md>) · [overview ↑](<_index.md>) · section 3/3 of [Basic dashboard embedding](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about basic embedding to control access and manage permissions for embedded dashboards directly from an external application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/embedding/basic); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Embedded dashboards offer a secure way for viewers to access dashboard data outside of Azure Databricks. All existing sharing settings apply. Intended viewers must be granted access to the dashboard. See [Who can access your dashboard?](<../share/_index.md>). When accessing an embedded dashboard, viewers are prompted to sign in to Azure Databricks, unless they have an active session from a recent sign-in to the same workspace.

To view an embedded dashboard:

- Navigate to the page where the dashboard has been embedded.
- If necessary, log in with Azure Databricks credentials.

### Ask Genie in embedded dashboards

When viewing an embedded dashboard that has been published with an [associated Genie Agent](<../genie_spaces/_index.md>), viewers can access the **Ask Genie** button to explore data using natural language questions.

To use Genie in an embedded dashboard:

1. Navigate to the embedded dashboard page.
2. If necessary, log in with Databricks credentials.
3. Click **Ask Genie** in the dashboard interface.
4. Type natural language questions about the dashboard data.

Genie uses the same permissions and data access as the published dashboard. See [Genie Agents with dashboards](<../genie_spaces/_index.md>) for more information about setting up and using Genie with dashboards.

Note

Ask Genie is only available in basic embedding. Ask Genie is not supported in [Ask Genie is not available in external embedding](<../external_embed/_index.md>). For external embedding scenarios, use the [Genie Conversation API](<../../11_Genie/conversation_api/_index.md>) to integrate natural language querying capabilities.

![Example sign in screen from an embedded dashboard](<../../_media/azure_embedded_signin_3019a7_677758.png>)

Note

If a registered user who has not been granted access to the dashboard tries to view it, they receive an error that says the dashboard is unavailable. See [Share a published dashboard](<../share/_index.md>) to learn how to adjust sharing settings.

## Refresh an embedded dashboard

All viewers of an embedded dashboard can manually refresh dashboards on demand. You can also set up a schedule to refresh dashboards periodically.

See [Manage scheduled dashboard updates and subscriptions](<../schedule_subscribe/_index.md>).

## Troubleshooting embedded dashboards

For common issues and resolutions when working with embedded dashboards, including theme display problems and blank iframes, see [Troubleshooting embedded dashboards](<../embedding.md#troubleshooting-embedded-dashboards>).

## Next steps

- **Configure embedding for external users**: See [What is embedding for external users?](<../external_embed/_index.md>).
- **Manage embedding permissions**: Control which domains can host embedded dashboards and configure workspace-level embedding settings. See [Manage dashboard and Genie Agent embedding](<../embed.md>).
- **Share published dashboards**: Configure sharing settings and permissions for your published dashboards with different user groups. See [Share a dashboard](<../share/_index.md>).
