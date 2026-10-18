---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notification_destinations/01_Networking_requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage notification destinations - Networking requirements

[← overview](<_index.md>) · [Use different credentials for each destination →](<02_Use_different_credentials_for_each.md>) · section 1/4 of [Manage notification destinations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to configure notification destinations for your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For webhook-based destinations, the receiving endpoint must meet the following requirements:

- Azure Databricks enforces the use of HTTPS for security. The notification destination must use Secure Sockets Layer (SSL) certificates signed by a trusted certificate authority.
- The notification destination must add both the workspace control plane and data plane outbound IP addresses to its allowlist:
  - For control plane webapp IP addresses, see [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).
  - For data plane outbound IP addresses, see the [`ip-ranges.json`](https://www.databricks.com/networking/v1/ip-ranges.json) file that Azure Databricks publishes. Search the file for your workspace's data plane region and allowlist the corresponding outbound IP addresses in your networking stack.

    Azure Databricks may update the outbound IPs as often as once every 30 days. Updated IPs become active as soon as 60 days after publication, so review the file regularly and update your allowlist before the activation window closes.

    To track changes between releases, save successive versions of the JSON file and compare the `timestampSeconds` value. Filter entries where:

    - The `service` field is `Databricks`
    - The `platform` field is `azure`
    - The `type` field is `outbound`

## Create a new notification destination

To configure a new notification destination

1. Click your username in the top bar of the workspace and select **Settings** from the dropdown.
2. In the **Workspace admin** section, click the **Notifications** tab.
3. Click the **Manage** button.
4. Click **+Add destination**.
5. Select a destination type. The following destinations are currently supported:
   - Email
   - [Slack](#slack-destination)
   - Webhook, with optional [OAuth authentication (Beta)](#oauth-webhook-destinations)
   - Microsoft Teams
   - [PagerDuty](#pagerduty-destination)
6. Configure the destination based on the type.
7. Click **Create**.

## Webhook payloads

The service that sends a notification defines the webhook payload. For the payloads that jobs send, see [HTTP webhook payloads](<../../07_Data_Engineering/notifications.md#webhook-payloads>). For the payload that Databricks SQL alerts send after a state change, see [SQL alert webhook payload](<../../09_Data_warehousing/webhook_payload.md>).
