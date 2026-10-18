---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/msft_cowork"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-cowork"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie plugin for Microsoft Copilot Cowork

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-cowork)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Databricks Genie to Microsoft Copilot Cowork through the Genie managed MCP server so users can query Databricks data with natural language.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-cowork](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-cowork); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The Genie plugin for Microsoft Copilot Cowork lets users ask natural-language questions about their Azure Databricks data directly from Copilot Cowork. The plugin connects Copilot Cowork to Genie through the [Genie managed MCP server](<../12_Unity_Gateway/built_in_mcp_services/_index.md>) provided by Azure Databricks. This page is for Azure Databricks account admins and Microsoft 365 admins setting up the integration. It covers configuring the OAuth connection, packaging the plugin manifest, and enabling the plugin in Copilot Cowork.

## Prerequisites

Before you begin, make sure you have the following:

- A Azure Databricks workspace with Genie enabled.
- Azure Databricks account admin access.
- Access to the [Teams Developer Portal](https://dev.teams.cloud.microsoft/home).
- [Node.js](https://nodejs.org/en/download) installed, which the Microsoft 365 Agents Toolkit CLI (`atk`) requires.
- The Genie Plugin for Copilot Cowork manifest template package:

  [Download the manifest template package](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-genie-cowork-plugin.zip)

## Step 1: Create the Azure Databricks OAuth app connection

In your Azure Databricks account console, create a custom OAuth app connection. See [Enable custom OAuth applications using the Azure Databricks UI](<enable_disable_oauth.md#enable-custom-app-ui>) for details. Use the following values for Copilot Cowork:

- **Redirect URLs**: `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`
- **Access scopes**: Select **All APIs**.
- **Client secret**: Generate a client secret. After you create the connection, copy and securely store the client secret and the **Client ID**. You can't retrieve the client secret later.

## Step 2: Create the OAuth client registration in the Teams Developer Portal

Register an OAuth client in the Teams Developer Portal using the connection details from Step 1, so Copilot Cowork can authenticate to your Azure Databricks workspace. For more information, see the [Microsoft documentation](https://learn.microsoft.com/en-us/microsoftteams/platform/messaging-extensions/api-based-oauth#configure-oauth-in-developer-portal).

1. In the Teams Developer Portal, go to **Tools** > **OAuth client registration**.
2. Click **New OAuth client registration** and provide the following:
   - **Registration name**: A descriptive name, for example, `Databricks Genie`.
   - **Base URL**: `https://<workspace-hostname>`, for example, `https://my-workspace.cloud.databricks.com`.
   - **Restrict usage by org**: Your Microsoft 365 organization.
   - **Restrict usage by app**: Leave blank.
   - **Client ID**: The client ID when you created a Azure Databricks OAuth app connection.
   - **Client secret**: The secret generated when you created a Azure Databricks OAuth app connection.
   - **Authorization endpoint**: `https://<workspace-hostname>/oidc/v1/authorize`
   - **Token endpoint**: `https://<workspace-hostname>/oidc/v1/token`
   - **Refresh endpoint**: `https://<workspace-hostname>/oidc/v1/token`
   - **Scope**: `genie`
3. Click **Save**, then copy the **OAuth client registration ID** to reference later.

## Step 3: Configure the manifest

Update the template manifest with your app ID, workspace hostname, and OAuth registration ID.

1. Unzip the manifest template package from [Prerequisites](#prerequisites), which includes `manifest.json`, `color.png`, and `outline.png`.
2. Open `manifest.json` and replace the following placeholders:
   - `<YOUR_APP_ID>`: Generate a new GUID. For example, run `uuidgen` in your terminal.
   - `<YOUR_WORKSPACE_HOSTNAME>`: Your Azure Databricks workspace hostname.
   - `<YOUR_OAUTH_REGISTRATION_ID>`: The registration ID copied from Step 2.

## Step 4: Package and install

Package the manifest files into a zip and install the app with the `atk` CLI.

1. Zip the three files together. The zip must contain them at the root directory, not inside a subfolder:

   ```bash
   cd /path/to/your/package/folder
   zip package.zip manifest.json color.png outline.png
   ```
2. Install the package:

   ```bash
   atk install --file-path package.zip --scope Shared
   ```

## Step 5: Enable the plugin in Copilot Cowork

Connect to the Genie plugin in Copilot Cowork. For more about plugins in Copilot Cowork, see the [Microsoft Documentation](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-plugins).

1. Open Microsoft Copilot Cowork.
2. Find the **Databricks Genie** plugin in the plugin list and turn on the toggle.
3. Click **Connect**. When the sign-in prompt appears, authenticate with your Azure Databricks credentials.

After you sign in, you can ask Copilot Cowork questions about your Azure Databricks data, for example, "How many orders came in last week?"
