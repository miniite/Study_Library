---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/connect/04_Sign_in_to_the_add_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up the Azure Databricks Excel Add-in - Sign in to the add-in

[← Option 2: Deploy as an individual user](<03_Option_2_Deploy_as_an_individual_u.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Set up the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Set up the Databricks Excel Add-in, deploy it for your organization, and sign in with SSO to connect workspaces to Excel for the web, Windows, or macOS.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If an administrator in your organization has deployed the Azure Databricks Excel Add-in, sign in and connect to your Azure Databricks workspace from Excel.

1. In Excel, under the Home tab, click the Azure Databricks Add-in.
2. The first time you sign in, connect to a workspace using one of the following options:

   - **Enter a workspace URL (recommended)**: Enter your Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). This option signs you in with workspace SSO. To sign in with a [custom URL](<../../25_Administration/custom_url.md>), verify that both the custom URL and the associated workspace URL are added to the add-in file. See [Set up the add-in file](#xml-prereqs).
   - **Use the account picker**: Click **Select account picker** to open `login.databricks.com`, and then select an allowlisted account and workspace.
3. Click **Sign in** and complete the authentication process to gain access to the Azure Databricks Excel Add-in.

After your first sign-in, the add-in remembers your workspaces. On later sign-ins, select a workspace from the drop-down menu, or use either option above to connect to a different workspace.

If you use Microsoft Entra ID authentication and the "Need admin approval" message appears, a Microsoft Entra admin must approve the Azure Databricks enterprise application before you can sign in. See ["Need admin approval" message on log in](#admin-approval-message).

## Change Azure Databricks workspace

If your add-in file specifies multiple Azure Databricks workspaces, you can switch between those workspaces. For more information, see [Set up the add-in file](#xml-prereqs).

To connect to a different Azure Databricks workspace, do the following:

1. In the upper-right of the Azure Databricks Add-in pane, click the three-dot menu next to the compute selector.
2. Click **Change workspace**.
3. Select the account your workspace is in, the workspace if prompted, and sign in.
