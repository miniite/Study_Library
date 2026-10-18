---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/connect/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the Azure Databricks Excel Add-in - Prerequisites

[← overview](<_index.md>) · [Option 1: Deploy from Microsoft 365 admin center →](<02_Option_1_Deploy_from_Microsoft_365.md>) · section 1/5 of [Set up the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Set up the Databricks Excel Add-in, deploy it for your organization, and sign in with SSO to connect workspaces to Excel for the web, Windows, or macOS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you install the Excel Add-in, verify that you have the following:

- Access to a Azure Databricks workspace with Unity Catalog enabled.
- Ensure a workspace admin has enabled the **Excel Connector** preview. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- Your Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) for each workspace that Excel should connect to.
- You have [Azure Databricks SQL access](<../../26_Security_compliance/entitlements.md>) and at least CAN USE permission on a [SQL warehouse](<../../18_Compute/sql_warehouse.md>). To import data with low latency, you can also use a [Lakehouse//RT](<../../18_Compute/real_time/_index.md>) warehouse, which supports imports only.
- Permissions to read data from Unity Catalog tables in your workspace.
- One of the following versions of Excel:
  - Excel 2019 or later on Mac
  - Excel on Windows (Microsoft 365)
  - Excel on the web
  - Excel on Mac (Microsoft 365)
- If you use a firewall or a cloud security platform, allowlist the Azure Databricks workspace URLs included in the add-in file.
- If your Microsoft Entra tenant blocks user consent for third-party apps, a Microsoft Entra admin must grant admin consent to the Azure Databricks single sign-on enterprise application before users can sign in with the account picker. This is not required if users sign in by entering a workspace URL directly. See ["Need admin approval" message on log in](#admin-approval-message).

### Set up the add-in file

Note

If you are an admin deploying the add-in through the Microsoft Marketplace, skip this section. The marketplace deployment uses PowerShell to configure workspace access instead of the add-in file. See [Deploy through Microsoft Marketplace](#marketplace-connect).

The add-in file is a small connector file that tells Excel how to securely connect to Azure Databricks. It acts as the digital handshake that ensures the add-in loads correctly and stays up to date every time you open Excel.

Download and set up the add-in file to use the Azure Databricks Excel Add-in. A single add-in file can connect to multiple Azure Databricks workspaces.

1. Download the Azure Databricks Excel add-in file:

   [Download the Excel add-in file](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-excel-manifest-azure.xml)
2. Edit the add-in file by specifying your [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>) as an `<AppDomain>` within the `AppDomains` section. Your workspace URL is the base URL you use to access your Azure Databricks workspace in a browser. To switch between multiple Azure Databricks workspaces, add each workspace URL to the add-in file.

   To sign in with a [custom URL](<../../25_Administration/custom_url.md>), add both the custom URL and the associated workspace URL as separate `<AppDomain>` entries, as shown in the following examples. Sign-in can redirect to either URL.

   ```xml
   <AppDomains>
      
      <AppDomain>https://www.databricks.com</AppDomain>
      <AppDomain>https://login.databricks.com</AppDomain>
      
      
      // highlight-next-line
      <AppDomain>https://adb-<workspace1-id>.<random-number>.azuredatabricks.net</AppDomain>
      // highlight-next-line
      <AppDomain>https://adb-<workspace2-id>.<random-number>.azuredatabricks.net</AppDomain>
      
      // highlight-next-line
      <AppDomain>https://<custom-url>.azuredatabricks.net</AppDomain>
   </AppDomains>
   ```

   Note

   Paste your workspace URL as plain text, without formatting. In most text editors, use `Ctrl+Shift+V` (Windows) or `Command+Shift+V` (macOS).
3. Save your changes. Verify that the file is properly formatted as an `.xml` file.
