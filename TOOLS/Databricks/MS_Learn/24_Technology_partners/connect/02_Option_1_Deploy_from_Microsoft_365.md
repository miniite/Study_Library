---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/connect/02_Option_1_Deploy_from_Microsoft_365"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the Azure Databricks Excel Add-in - Option 1: Deploy from Microsoft 365 admin center

[← Prerequisites](<01_Prerequisites.md>) · [Option 2: Deploy as an individual user →](<03_Option_2_Deploy_as_an_individual_u.md>) · section 2/5 of [Set up the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Set up the Databricks Excel Add-in, deploy it for your organization, and sign in with SSO to connect workspaces to Excel for the web, Windows, or macOS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a global administrator, you can deploy the Azure Databricks Excel Add-in to users in your organization. You can deploy the add-in as a custom app using the add-in file or install it from the Microsoft Marketplace.

To install the Azure Databricks Excel Add-in as a Microsoft 365 Admin, you must have the `global admin` permission. As an administrator, you can determine which users in your organization can use add-ins. For more about global admins on Microsoft 365, see the [Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference#global-administrator).

Access the Microsoft 365 admin center [here](https://admin.cloud.microsoft/).

Note

Databricks recommends deploying the Azure Databricks Excel Add-in as a custom app.

### Deploy as a custom app

Deploy the add-in using a custom manifest file. Download and set up the add-in file provided in the [Prerequisites](#xml-prereqs).

1. In the Microsoft 365 admin center, go to **Settings > Integrated apps** and click the **Add-ins** link.
2. Click **Deploy Add-in** and click **Next**.
3. Click **Upload custom apps** as the option to deploy a new add-in.
4. Select the option to upload a manifest. Click **Choose File** and upload the add-in file.
5. Choose which users should have access to the add-in.
6. Click **Deploy**.

For detailed steps about uploading the Azure Databricks Excel Add-in, see the [Microsoft documentation](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-deployment-of-add-ins).

### Deploy from Microsoft Marketplace

Install the add-in from the Microsoft Marketplace and use PowerShell to configure workspace access. Installing the add-in alone doesn't connect it to your Azure Databricks workspaces. Follow all the steps below, including allowlisting your workspace URLs with PowerShell.

#### Prerequisites

- [PowerShell](https://learn.microsoft.com/en-us/powershell/) is installed on your machine.
- You must run Windows PowerShell as an administrator.

#### Install the add-in

1. In the Microsoft 365 admin center, go to **Settings > Integrated apps** and click the **Get Apps** link.
2. Search for "Azure Databricks Add-in for Excel".
3. Click **Get it now**.
4. Deploy the add-in to yourself by selecting **Just me** under **Assign Users**.
5. Click **Deploy**.

For detailed steps about deploying the Azure Databricks Excel Add-in from the Microsoft Marketplace, see the [Microsoft documentation](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-deployment-of-add-ins).

#### Configure workspace access

After installing the add-in, use PowerShell to allowlist your Azure Databricks workspace URLs.

Note

The PowerShell connection to the Office 365 admin center can time out. If a command fails, reopen PowerShell and reconnect by running `Connect-OrganizationAddInService`.

1. Open PowerShell and run as an administrator. For more information, see the [Microsoft documentation](https://learn.microsoft.com/en-us/powershell/scripting/windows-powershell/starting-windows-powershell?view=powershell-7.5#run-with-administrative-privileges).
2. Install and import the Office 365 centralized deployment module:

   ```powershell
   Install-Module -Name O365CentralizedAddInDeployment
   Import-Module O365CentralizedAddInDeployment
   ```
3. Connect and log in to your Office 365 tenant as an admin:

   ```powershell
   Connect-OrganizationAddInService
   ```
4. Confirm that the add-in was deployed. The Azure Databricks Add-in for Excel should appear in the list.

   ```powershell
   Get-OrganizationAddIn
   ```

   If the add-in does not appear, it might need to be redeployed or might still be deploying.
5. Allowlist Azure Databricks workspace URLs. Replace each `<workspace-url>` with the URL of a workspace you want to allow. You can include as many workspace URLs as you need. To support a [custom URL](<../../25_Administration/custom_url.md>), include both the custom URL and the associated workspace URL.

   ```powershell
   Set-OrganizationAddInOverrides -ProductId d75dbea5-bf93-49b8-9a49-bdf4e9d6f052 `
     -AppDomains "https://adb-<workspace1-id>.<random-number>.azuredatabricks.net", "https://adb-<workspace2-id>.<random-number>.azuredatabricks.net", "https://<custom-url>.azuredatabricks.net"
   ```

   The product ID for Azure Databricks is `d75dbea5-bf93-49b8-9a49-bdf4e9d6f052`.

   The command might return `There was an error uploading the Add-In` even when the workspace URLs are allowlisted successfully. Before you run the command again, complete the next step to check whether the allowlisting was applied.
6. Confirm correct allowlisting. The workspace URLs you allowlisted should appear in the `AppDomains` section.

   ```powershell
   Get-OrganizationAddInOverrides -ProductId d75dbea5-bf93-49b8-9a49-bdf4e9d6f052
   ```

#### Test the add-in

1. In Excel, find the Azure Databricks Add-in.
2. Sign in and connect to one of the workspaces you allowlisted.

Note

Allowlisting changes can take some time to sync. If authentication fails, confirm that you are connecting to an allowlisted workspace. If the workspace is correct, close Excel and try again later.

#### Deploy to your organization

1. In the Microsoft 365 admin center, go to **Settings > Integrated apps**.
2. Select the Azure Databricks Add-in that you installed and configured.
3. Click the **Users** tab and choose whether to deploy to your entire organization or a specific group of users.

Note

As an administrator, share the account name associated with the workspaces that you allowlisted with the users who plan to use the Azure Databricks Excel Add-in. See [Sign in to the add-in](#user-sign-in).
