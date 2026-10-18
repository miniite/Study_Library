---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_mi_auth/03_Step_7_Configure_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities with Azure Databricks - Step 7: Configure authentication

[← Step 5: Create and log in to an Azure VM](<02_Step_5_Create_and_log_in_to_an_Azu.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use Azure managed identities with Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to set up and use Azure managed identities authentication for Azure Databricks to authenticate managed identities for Azure resources with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Install and configure the Databricks CLI on your Azure VM to use Azure managed identities authentication.

### Install the CLI

From your SSH session on the Azure VM, install the Databricks CLI:

```bash
sudo apt install unzip
curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sudo sh
```

Verify the installation:

```bash
databricks -v
```

### Add configuration profiles

Create or edit the `.databrickscfg` file in your home directory (`~/.databrickscfg`) with the following content. See [Azure Databricks configuration profiles](<../config_profiles.md>).

Replace the following values:

- `<account-console-url>` with your Azure Databricks [account console](https://accounts.azuredatabricks.net) URL.
- `<account-id>` with your Azure Databricks account ID. See [Locate your account ID](<../../25_Administration/account_settings.md#account-id>).
- `<azure-managed-identity-application-id>` with the **Client ID** value for your managed identity from Step 1.
- `<workspace-url>` with your [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- `<azure-workspace-resource-id>` with the Azure resource ID from Step 4.
- Optionally, replace the suggested configuration profile names `AZURE_MI_ACCOUNT` and `AZURE_MI_WORKSPACE` with different names.

If you don't need [account-level operations](https://docs.databricks.com/api/account), omit the `[AZURE_MI_ACCOUNT]` section.

```
[AZURE_MI_ACCOUNT]
host            = <account-console-url>
account_id      = <account-id>
azure_client_id = <azure-managed-identity-application-id>
azure_use_msi   = true

[AZURE_MI_WORKSPACE]
host                        = <workspace-url>
azure_workspace_resource_id = <azure-workspace-resource-id>
azure_client_id             = <azure-managed-identity-application-id>
azure_use_msi               = true
```

## Step 8: Test the configuration

Test the configuration by running Databricks CLI commands from your SSH session on the Azure VM.

To test account-level access (if you configured it in Step 7):

```bash
databricks account users list -p AZURE_MI_ACCOUNT
```

To test workspace-level access:

```bash
databricks users list -p AZURE_MI_WORKSPACE
```

If you renamed the configuration profiles in Step 7, replace `AZURE_MI_ACCOUNT` or `AZURE_MI_WORKSPACE` with your custom names.
