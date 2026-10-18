---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pat/03_Perform_personal_access_token_auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure Databricks personal access tokens (legacy) - Perform personal access token authentication

[← Create personal access tokens for service principals](<02_Create_personal_access_tokens_for.md>) · [Use the Azure Databricks REST API to issue personal access tokens →](<04_Use_the_Azure_Databricks_REST_API.md>) · section 3/4 of [Authenticate with Azure Databricks personal access tokens (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to set up Azure Databricks authentication by using Azure Databricks personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To configure Azure Databricks personal access token authentication, set the following associated environment variables, `.databrickscfg` fields, Terraform fields, or `Config` fields:

- The Azure Databricks host, specified as the target Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- The Azure Databricks personal access token for the Azure Databricks user account.

To perform Azure Databricks personal access token authentication, integrate the following within your code, based on the participating tool or SDK:

### Environment

To use environment variables for a specific Azure Databricks authentication type with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

Set the following environment variables:

- `DATABRICKS_HOST`, set to the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- `DATABRICKS_TOKEN`, set to the token string.

### Profile

Create or identify an Azure Databricks [configuration profile](<../config_profiles.md>) with the following fields in your `.databrickscfg` file. If you create the profile, replace the placeholders with the appropriate values. To use the profile with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

Set the following values in your `.databrickscfg` file. In this case, the host is the Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`:

```
[<some-unique-configuration-profile-name>]
host  = <workspace-url>
token = <token>
```

Instead of manually setting the values, you can use the Databricks CLI to set these values instead:

Note

The following procedure uses the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to create an Azure Databricks [configuration profile](<../config_profiles.md>) with the name `DEFAULT`. If you already have a `DEFAULT` configuration profile, this procedure overwrites your existing `DEFAULT` configuration profile.

To check whether you already have a `DEFAULT` configuration profile, and to view this profile's settings if it exists, use the Databricks CLI to run the command `databricks auth env --profile DEFAULT`.

To create a configuration profile with a name other than `DEFAULT`, replace the `DEFAULT` part of `--profile DEFAULT` in the following `databricks configure` command with a different name for the configuration profile.

1. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to create an Azure Databricks [configuration profile](<../config_profiles.md>) named `DEFAULT` that uses Azure Databricks personal access token authentication. To do this, run the following command:

   ```bash
   databricks configure --profile DEFAULT
   ```
2. For the prompt **Databricks Host**, enter your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
3. For the prompt **Personal Access Token**, enter the Azure Databricks personal access token for your workspace.

### CLI

For the Databricks CLI, run the `databricks configure` command. At the prompts, enter the following settings:

- The Azure Databricks host, specified as the target Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- The Azure Databricks personal access token for the Azure Databricks user account.

For more information, see [Personal access token authentication (legacy)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#token-auth).

### Connect

Note

Azure Databricks personal access token authentication is supported on the following Databricks Connect versions:

- For Python, Databricks Connect for Databricks Runtime 13.3 LTS and above.
- For Scala, Databricks Connect for Databricks Runtime 13.3 LTS and above.

For Databricks Connect, use the Databricks CLI to set the values in your `.databrickscfg` file, for Azure Databricks [workspace-level operations](https://docs.databricks.com/api/workspace) as specified in the [Profile section](<_index.md>).

The following procedure creates an Azure Databricks configuration profile named `DEFAULT`, which overwrites any existing `DEFAULT` profile. To check if a `DEFAULT` profile exists, run `databricks auth env --profile DEFAULT`. If it exists, use a different profile name.

1. Run the following command to create an Azure Databricks configuration profile named `DEFAULT` that uses personal access token authentication.

   ```bash
   databricks configure \
     --configure-cluster \
     --profile DEFAULT
   ```
2. For the prompt **Databricks Host**, enter your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
3. For the prompt **Personal Access Token**, enter the personal access token for your workspace.
4. In the list of available clusters, select the target Azure Databricks cluster in your workspace. You can type any part of the cluster's display name to filter the list of available clusters.
