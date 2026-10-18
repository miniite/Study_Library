---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_teams/07_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Genie app in Microsoft Teams - Troubleshooting

[← Required app permissions on Microsoft](<06_Required_app_permissions_on_Micros.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Databricks Genie app in Microsoft Teams](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - The Databricks Genie app in Microsoft Teams lets users ask natural-language data questions and get answers in a Microsoft Teams DM, channel, or group chat.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-teams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### "Need admin approval" message on log in

The following "Need admin approval" message appears when you log in to your Azure Databricks workspace because the Microsoft Entra tenant is blocking user consent for the Azure Databricks application. If administrator consent is not granted, Microsoft Entra ID continues to block the login flow even if you have direct workspace access.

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
