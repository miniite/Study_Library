---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up authorization for the Databricks IDE extension

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/authentication)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up authorization and authentication between the Databricks extension for Visual Studio Code and your Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to set up authorization and authentication between the Databricks IDE extension and your Azure Databricks workspace if you haven't already configured the extension through project setup. See [Databricks IDE extension](<vscode_ext.md>).

The Databricks IDE extension implements portions of the [Databricks unified authentication](<unified_auth.md>) standard, which enables you to configure Azure Databricks OAuth 2.0-based authorization once and then use that configuration across multiple Azure Databricks tools and SDKs without further authorization and authentication configuration changes. It also provides automatic refreshes of active access tokens, reducing your process complexity when developing.

Databricks recommends [OAuth interactive user authorization](<oauth_u2m/_index.md>), which is easy to configure using the Databricks IDE extension. See [Set up OAuth authorization and authentication](#oauth-u2m).

Otherwise if you are using [Authenticate with Azure Databricks personal access tokens (legacy)](<pat/_index.md>), [Authorize service principal access to Azure Databricks with OAuth](<oauth_m2m/_index.md>), or [Authenticate with Microsoft Entra service principals](<azure_sp/_index.md>), see [Set up authentication with a configuration profile](#auth-profile). For [Authenticate with the Azure CLI](<azure_cli/_index.md>), see [Set up Azure CLI authentication](#auth-azure-cli).

Note

The Databricks IDE extension does not support authentication using Azure managed identities (formerly Azure Managed Service Identities (MSI)), but [Databricks Connect](<databricks_connect_fba110.md>) used without the Databricks IDE extension does. To install Databricks Connect, see [Install Databricks Connect for Python](<install_44c0b6.md>).

## Set up OAuth authorization and authentication

Azure Databricks supports OAuth 2.0-based authorization and authentication, and simplifies access token management with [Databricks unified authentication](<unified_auth.md>). For more details on user and service principal authorization with Azure Databricks, see [Authorize access to Azure Databricks resources](<auth.md>).

To complete the setup for OAuth authorization, open your VSCode project with the Databricks IDE extension enabled:

1. In the **Configuration** view, click **Auth Type**, and then click the gear (**Sign in to Databricks workspace**) icon.

   ![Sign in to Databricks workspace](<../_media/sign_in_to_databricks_workspace_eeb69b_390f42.png>)
2. If you already have an authentication [configuration profile](<config_profiles.md>) in this list that has the **Authenticate using OAuth (User to Machine)** label and that you know corresponds to the target Databricks host, select it from the list, and then do the following:

   1. If prompted, complete any on-screen instructions in your web browser to finish authenticating with Azure Databricks.
   2. If also prompted, allow **all-apis** access.
   3. Skip ahead to [Select compute for running code and jobs](<configure/_index.md>).
3. In the **Command Palette**, for **Select authentication method**, click **OAuth (user to machine)**.
4. For **Select authentication method**, select **OAuth (user to machine)**.
5. Enter some name for the associated Azure Databricks authentication profile.
6. In the **Configuration** view, click **Login to Databricks**.

   ![Login to Databricks](<../_media/login_to_databricks_aa6675_e7fd1a.png>)
7. In the **Command Palette**, for **Select authentication method**, select the name of the authentication configuration profile that you just created.
8. If prompted, complete any on-screen instructions in your web browser to finish authenticating with Azure Databricks. If also prompted, allow **all-apis** access.
9. After you have successfully logged in, return to Visual Studio Code.

## Set up authentication with a configuration profile

The following instructions assume that you have already set up an Azure Databricks configuration profile with the required fields for your Azure Databricks authentication type. To create a profile, see [Azure Databricks configuration profiles](<config_profiles.md>). To configure settings for the profile, see the **Profile** tab or section for your authentication type in [Authorize access to Azure Databricks resources](<auth.md>).

To select the configuration profile that you want the extension to use, with your project and the extension open, do the following:

1. In the **Configuration** view, click **Auth Type**, and then click the gear (**Sign in to Databricks workspace**) icon.

   ![Sign in to Databricks workspace](<../_media/sign_in_to_databricks_workspace_eeb69b_390f42.png>)
2. In the **Command Palette**, select your target Azure Databricks configuration profile in the list.

   Tip

   The target workspace host can be changed later by modifying the target `workspace` setting in the `databricks.yml` configuration file associated with the project. See [targets](<reference_7081ff/12_targets.md#targets>).

If you do not have a configuration profile, you can create one that authenticates by using a Azure Databricks personal access token for example, as follows:

1. With your project and the extension open, in the **Configuration** view, click **Auth Type** or **Login to Databricks**, and then click the gear (**Sign in to Databricks workspace**) icon.

   ![Sign in to Databricks workspace](<../_media/sign_in_to_databricks_workspace_eeb69b_390f42.png>)
2. In the **Command Palette**, select **Personal Access Token**.
3. Complete the on-screen prompts to do the following:

   1. Enter some name for the associated Azure Databricks authentication profile.
   2. Generate the personal access token in your Azure Databricks workspace and then copy the token's value.
   3. Return to the extension and enter the copied token's value.

The extension creates a folder in your project named `.databricks` with a file named `databricks.env`, if it does not already exist. This file contains the workspace host that you entered, along with other Azure Databricks configuration details used by the Databricks IDE extension.

The extension also adds a hidden `.gitignore` file to the project if the file does not exist or if an existing `.gitignore` cannot be found in any parent folders. If a new `.gitignore` file is created, the extension adds a `.databricks/` entry to this new file. If the extension finds an existing `.gitignore` file, it adds a `.databricks/` entry to the existing file.

## Set up Azure CLI authentication

Azure Databricks supports authentication with the [Azure CLI](<azure_cli/_index.md>) installed locally. This enables you to generate short-lived (one hour) Microsoft Entra ID tokens, which eliminates the risk of accidentally exposing longer-lived tokens such as Azure Databricks personal access tokens through version control checkins or other means.

With your project and the extension opened, and the Azure CLI installed locally, do the following:

1. In the **Configuration** view, click **Configure Databricks**.

   Note

   If **Configure Databricks** is not visible, click the gear (**Configure workspace**) icon next to **Configuration** instead.

   ![Gear icon to configure workspace settings 1](<../_media/config_ws_93d1cf_db0b88.png>)
2. In the **Command Palette**, for **Databricks Host**, enter your [per-workspace URL](<../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`. Then press **Enter**.
3. Select **Azure CLI**.
