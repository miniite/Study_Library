---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/genie_slack/07_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app for Slack - Troubleshooting

[← Monitor usage with audit logs](<06_Monitor_usage_with_audit_logs.md>) · [overview ↑](<_index.md>) · section 7/7 of [Databricks Genie app for Slack](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - The Databricks Genie app for Slack lets users ask natural-language data questions in a Slack DM, group, or channel by mentioning @Genie for instant answers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack](https://learn.microsoft.com/en-us/azure/databricks/genie-one/genie-slack); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### "Need admin approval" message on log in

If you use Microsoft Entra ID to authenticate to your Azure Databricks workspace, the following "Need admin approval" message can appear when you log in. This happens because the Microsoft Entra tenant is blocking user consent for the Azure Databricks application. If administrator consent is not granted, Microsoft Entra ID continues to block the login flow even if you have direct workspace access.

![Need admin approval message on log in](<../../_media/excel_admin_approval_7cc7ec_302dcb.png>)

To resolve this, a Microsoft Entra user with appropriate administrator roles must grant tenant-wide administrator consent to the Azure Databricks enterprise application.

Ask the Microsoft Entra admin to visit the following link. Replace `{TENANT_ID}` with your Microsoft Entra tenant ID:

```text
https://login.microsoftonline.com/{TENANT_ID}/adminconsent?client_id=aaec40b0-c0ae-4211-a98b-6fc160abb71b
```

If the link fails, the admin can grant consent manually:

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID** > **Enterprise apps** > **All applications** and find the Azure Databricks enterprise application used for single sign-on. To identify the application, search for the Application ID `aaec40b0-c0ae-4211-a98b-6fc160abb71b`.
2. Grant admin consent for the permissions requested by the Azure Databricks enterprise app:
   1. Under **Security**, click **Permissions**.
   2. Click **Grant admin consent**.

For detailed instructions, see the [Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent).

## Frequently asked questions

### My private (ephemeral) messages in a channel disappeared. What happened?

A Slack ephemeral message disappears from the user's view in any of the following situations:

- The user reloads or refreshes the Slack client.
- The user switches platforms, for example, from desktop to mobile.
- The user logs out, logs back in, or the session expires.
- The Slack app process closes and reopens.

## Additional resources

- [Use Genie One](<../../11_Genie/genie_one/_index.md>)
- [Chat in Genie One](<../../11_Genie/chat/_index.md>)
- [Connect Genie Code to MCP servers](<../../11_Genie/mcp/_index.md>)
- [Slack and Microsoft Teams Genie app destinations](<../../25_Administration/notification_destinations/_index.md>)
- [Databricks help center](https://help.databricks.com)
