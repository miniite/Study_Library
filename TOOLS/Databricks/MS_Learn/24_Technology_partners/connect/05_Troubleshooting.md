---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/connect/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the Azure Databricks Excel Add-in - Troubleshooting

[← Sign in to the add-in](<04_Sign_in_to_the_add_in.md>) · [overview ↑](<_index.md>) · section 5/5 of [Set up the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Set up the Databricks Excel Add-in, deploy it for your organization, and sign in with SSO to connect workspaces to Excel for the web, Windows, or macOS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### "Authentication in progress" message on log in

If you see an "Authentication in progress" window when trying to log in to Azure Databricks from the add-in, your workspace might not have been correctly added to the custom add-in file. Verify that you have configured your workspace correctly under `<AppDomains>`.

### "Need admin approval" message on log in

The following "Need admin approval" message appears when you log in to your Azure Databricks workspace from the Excel add-in because the Microsoft Entra tenant is blocking user consent for the Azure Databricks application. This applies only when you sign in with the account picker (`login.databricks.com`); to avoid it, enter your workspace URL directly when you sign in. If administrator consent is not granted, Microsoft Entra ID continues to block the login flow even if you have direct workspace access.

![Need admin approval message in the Excel add-in](<../../_media/excel_admin_approval_7cc7ec_302dcb.png>)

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

### Unable to use resources

If you're unable to use Azure Databricks resources, such as SQL warehouses, in the Azure Databricks Add-in, try one of the following methods depending on which version of Excel you're using:

- **Excel for the web**: Restart the sheet or change workspaces and log back in to the same workspace. See [Change Azure Databricks workspace](#change-workspace).
- **Excel Desktop**: Reload the add-in by clicking the information icon in the upper-right corner and selecting **Reload**.

## Next steps

- [Import and query data using the Azure Databricks Excel Add-in](<../query_data/_index.md>)
- [Use Genie One in Microsoft Excel](<../genie.md>)
