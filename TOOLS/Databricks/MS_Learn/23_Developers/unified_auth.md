---
id: "TOOLS/Databricks/MS_Learn/23_Developers/unified_auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/unified-auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks unified authentication

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/unified-auth)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Databricks unified authentication for simplified authorization of access from tools and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/unified-auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/unified-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks unified authentication provides a consistent way to configure and automate authentication as part of OAuth authorization. You define authentication once and reuse the same configuration across supported Azure Databricks tools and SDKs. This avoids maintaining separate credentials for each tool and ensures consistent authentication behavior across environments.

When you use user-to-machine (U2M) OAuth with these tools, you can authenticate as your own user identity. You can also act as a service principal you manage with OAuth on-behalf-of (OBO), for example to run a tool with the service principal's identity without configuring a secret. See [Authenticate as a service principal using OAuth OBO](<oauth_m2m/_index.md>).

## Participating tools and SDKs

Participating Databricks tools and SDKs include:

- [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/)
- [Databricks Terraform provider](<terraform/_index.md>)
- [Databricks Connect](<databricks_connect_fba110.md>)
- [Databricks extension for Visual Studio Code](<vscode_ext.md>)
- [Databricks SDK for Python](<sdk_python/_index.md>)
- [Databricks SDK for Java](<sdk_java/_index.md>)
- [Databricks SDK for Go](<sdk_go/_index.md>)

All tools and SDKs support authentication through environment variables and Azure Databricks [configuration profiles](<config_profiles.md>). The Databricks Terraform provider and the Python, Java, and Go SDKs also let you configure authentication directly in code. For details, see the tool or SDK’s [documentation](<dev_tools.md>).

## Authentication method priority

This section explains how tools and SDKs prioritize authentication methods and where they look for credentials.

### Default authentication order

Tools and SDKs attempt authentication methods in this order and stop after the first success:

1. [Personal access tokens (legacy)](<pat/_index.md>)
2. [OAuth machine-to-machine (M2M)](<oauth_m2m/_index.md>)
3. [OAuth user-to-machine (U2M)](<oauth_u2m/_index.md>)
4. [Azure managed identity](<azure_mi/_index.md>)
5. [Azure service principal](<azure_sp/_index.md>)
6. [Azure CLI](<azure_cli/_index.md>)

Note

To force an SDK to use a specific method, set the Databricks authentication type field in the `Config` API.

### Credential lookup order

For each authentication method, tools and SDKs search for credentials in this order:

1. **SDK Config fields:** Direct configuration in code (SDKs only)
2. **Environment variables:** Platform-specific variables
3. **Configuration profile:** `.databrickscfg` file `DEFAULT` profile

1. **Azure CLI cached credentials:** See [Authenticate with the Azure CLI](<azure_cli/_index.md>)

### Best practices

For maximum portability across environments, do the following:

1. Create a custom [configuration profile](<config_profiles.md>) in your `.databrickscfg` file
2. Add required fields for your chosen authentication type
3. Set the `DATABRICKS_CONFIG_PROFILE` environment variable to your profile name

For a complete list of supported environment variables and configuration fields, see [Environment variables and fields for unified authentication](<env_vars.md>).
