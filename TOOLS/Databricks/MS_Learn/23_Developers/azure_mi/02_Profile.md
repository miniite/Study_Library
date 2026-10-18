---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_mi/02_Profile"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure managed identities - Profile

[← Environment](<01_Environment.md>) · [Terraform →](<03_Terraform.md>) · section 2/4 of [Authenticate with Azure managed identities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to set up authentication for Azure Databricks by using managed identities for Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create or identify an Azure Databricks [configuration profile](<../config_profiles.md>) with the following fields in your `.databrickscfg` file. If you create the profile, replace the placeholders with the appropriate values. To use the profile with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

For [account-level operations](https://docs.databricks.com/api/account), set the following values in your `.databrickscfg` file. In this case, the Azure Databricks account console URL is `https://accounts.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host            = <account-console-url>
account_id      = <account-id>
azure_client_id = <azure-managed-identity-application-id>
azure_use_msi   = true
```

For [workspace-level operations](https://docs.databricks.com/api/workspace), set the following values in your `.databrickscfg` file. In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host            = <workspace-url>
azure_client_id = <azure-managed-identity-application-id>
azure_use_msi   = true
```

Databricks recommends using `host` and explicitly assigning the identity to the workspace. Alternatively, use `azure_workspace_resource_id` with the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.

## CLI

For the Databricks CLI, do one of the following:

- Set the environment variables as specified on the **Environment** tab.
- Set the values in your `.databrickscfg` file as specified on the **Profile** tab.

Environment variables always take precedence over values in your `.databrickscfg` file.

See also [Azure managed identities authentication](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#azure-mi-auth).

## Connect

Note

Databricks Connect relies on the Databricks SDK for Python for authentication. The Databricks SDK for Python has not yet implemented Azure managed identities authentication.

## VS Code

Note

The Databricks IDE extension does not yet support Azure managed identities authentication.
