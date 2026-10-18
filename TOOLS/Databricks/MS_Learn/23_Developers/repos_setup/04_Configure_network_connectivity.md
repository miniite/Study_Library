---
id: "TOOLS/Databricks/MS_Learn/23_Developers/repos_setup/04_Configure_network_connectivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Git integration for Git folders - Configure network connectivity

[← Configure Git commit identity](<03_Configure_Git_commit_identity.md>) · [Security features →](<05_Security_features.md>) · section 4/5 of [Configure Git integration for Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Configure Git integration for Databricks Git folders, including credentials, network connectivity, and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup](https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Git folders require network connectivity to your Git provider. Most configurations work over the internet without additional setup. However, you might need extra configuration if you have:

- IP allowlists on your Git provider
- Self-hosted Git servers (GitHub Enterprise, Bitbucket Server, GitLab Self-managed)
- Private network hosting

Git folders with [Git CLI access](<../git_operations_with_repos/_index.md>) run UI-based Git operations on serverless compute. Workspace admins must ensure that serverless compute can reach your Git provider.

To connect serverless compute to a private Git server, configure a network connectivity configuration (NCC) with private endpoint rules. See [Configure Databricks Serverless Private Git](<../serverless_private_git.md>) for setup steps. You don't need to enable the Serverless Private Git preview to use NCC connectivity.

To enable serverless compute, see [Connect to serverless compute](<../../18_Compute/serverless.md>).

### Configure IP allowlists

If your Git server is internet-accessible but uses an IP allowlist, such as [GitHub allow lists](https://docs.github.com/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization):

1. Find your Databricks control plane network address translation (NAT) IP address for your region at [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions).
2. Add this IP address to your Git server's IP allowlist.

### Configure private Git servers

If you host a private Git server, see [Set up private Git connectivity for Azure Databricks Git folders](<../git_proxy/_index.md>) or contact your Databricks account team for setup instructions.
