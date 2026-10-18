---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notification_destinations/02_Use_different_credentials_for_each"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage notification destinations - Use different credentials for each destination

[← Networking requirements](<01_Networking_requirements.md>) · [OAuth authentication for webhook destinations →](<03_OAuth_authentication_for_webhook_d.md>) · section 2/4 of [Manage notification destinations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure notification destinations for your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The configuration of a destination is securely stored encrypted in your Azure Databricks workspace. For destinations that require you to provide a URL or credentials, Azure Databricks recommends using different credentials for each configured destination. This limits the impact if a third-party endpoint is compromised. These include:

- Slack using a webhook: the URL to which the notification is sent.
- Microsoft Teams using a webhook: the URL to which the notification is sent.
- PagerDuty: integration key used to uniquely route notifications to a PagerDuty service.
- Webhook: a username and password for HTTP Basic authentication, or a client ID and client secret for [OAuth authentication (Beta)](#oauth-webhook-destinations).

Using different secrets for each configured destination allows you to individually revoke access of individual notification destinations without impacting the operation of all other destinations in your Azure Databricks workspace.
