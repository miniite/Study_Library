---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/share/03_Publish_a_dashboard"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Share a dashboard - Publish a dashboard

[← Who can access your dashboard?](<02_Who_can_access_your_dashboard.md>) · [Share a published dashboard →](<04_Share_a_published_dashboard.md>) · section 3/6 of [Share a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to publish and share insights with your team using dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share](https://learn.microsoft.com/en-us/azure/databricks/dashboards/share/share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can share a dashboard, you must publish it. Publishing creates a snapshot of your dashboard that viewers can access. The published version remains unchanged until you publish again, even if you continue editing the draft.

To publish a dashboard:

1. Open the draft dashboard.
2. Click **Publish** in the upper-right corner of the dashboard.
3. Choose one of the following data permission options:
   - **Share data permissions (default)**: Viewers run queries using the publisher's data permissions. Use this option to share with users who do not have access to the underlying data. The **Publisher Credential** field shows the selected credential, which defaults to your user account. To publish using a service principal's credentials instead, click the kebab menu next to this option and select a service principal.
   - **Individual data permissions**: Viewers run queries using their own credentials. Use this option when viewers should see data based on their own permissions.
4. Click **Publish**.

After you publish, the **Sharing** dialog opens automatically, allowing you to immediately share the published dashboard.
