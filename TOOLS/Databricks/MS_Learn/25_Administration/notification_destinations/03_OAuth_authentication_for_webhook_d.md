---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notification_destinations/03_OAuth_authentication_for_webhook_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage notification destinations - OAuth authentication for webhook destinations

[← Use different credentials for each destination](<02_Use_different_credentials_for_each.md>) · [Slack and Microsoft Teams Genie app destinations →](<04_Slack_and_Microsoft_Teams_Genie_ap.md>) · section 3/4 of [Manage notification destinations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure notification destinations for your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notification-destinations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Destination Type Generic Webhook Oauth** from the **Previews** page. See  [Manage workspace-level previews](<../manage_previews.md#workspace>).

Use OAuth 2.0 client credentials to send notifications to an endpoint that requires an access token. Azure Databricks obtains the token from your identity provider and uses it to authenticate the notification request.

Your identity provider must support the client credentials grant. Both the receiving endpoint and the token endpoint must use HTTPS.

To create an OAuth webhook destination:

1. In **Settings** > **Notifications**, click **Manage**, then **+Add destination**.
2. Enter a name and select **Webhook** for **Type**.
3. For **Authentication mode**, select **OAuth**.
4. Enter the following values:
   - **URL**: The endpoint that receives notifications.
   - **Client ID** and **Client secret**: The credentials issued by your identity provider.
   - **Token endpoint URL**: The endpoint from which Azure Databricks obtains an access token.
   - **Scopes** and **Audience**: Enter these optional values if required by your identity provider. Separate multiple scopes with commas.
5. Click **Create**.

The client ID, client secret, and token endpoint URL are required together. OAuth cannot be combined with HTTP Basic authentication.

To verify the configuration, open the destination's three-dot menu and click **Test**. Azure Databricks obtains an access token and sends a sample notification. If the test fails, check the credentials, scopes, audience, receiver permissions, and network access to both endpoints.

## Slack destination

To set up a webhook-based Slack destination, follow the instructions in [Incoming webhooks for Slack](https://api.slack.com/messaging/webhooks). Paste the generated URL into your Azure Databricks notification destination. To use the Databricks Genie app instead, see [Slack and Microsoft Teams Genie app destinations](#databricks-app-destinations).
