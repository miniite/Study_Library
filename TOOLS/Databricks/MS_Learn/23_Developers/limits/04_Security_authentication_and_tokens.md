---
id: "TOOLS/Databricks/MS_Learn/23_Developers/limits/04_Security_authentication_and_tokens"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/limits"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks Git folder limits and reference - Security, authentication, and tokens

[← Source management](<03_Source_management.md>) · [CI/CD and MLOps →](<05_CI_CD_and_MLOps.md>) · section 4/5 of [Azure Databricks Git folder limits and reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about size limits, supported features, security considerations, and CI/CD behavior for Databricks Git folders.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/limits](https://learn.microsoft.com/en-us/azure/databricks/repos/limits); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks stores Git credentials in the control plane, not in your local environment. The following topics cover how Git folder contents are encrypted, how tokens are stored and audited, and what to do if you run into authentication issues.

### Issue with a conditional access policy (CAP) for Microsoft Entra ID

You might get a "denied access" error when cloning a repository if:

- Your Azure Databricks workspace uses Azure DevOps with Microsoft Entra ID authentication.
- You've enabled a conditional access policy in Azure DevOps and an Microsoft Entra ID conditional access policy.

To resolve this, add an exclusion to the conditional access policy (CAP) for Azure Databricks IP addresses or users.

For more information, see [Conditional access policies](https://learn.microsoft.com/en-us/azure/active-directory/conditional-access/concept-conditional-access-policies).

### Allowlist with Microsoft Entra ID tokens

If you use Microsoft Entra ID for authenticating with Azure DevOps, the default allowlist restricts Git URLs to:

- `dev.azure.com`
- `visualstudio.com`

For more information, see [Git URL allowlists](<../repos_setup/_index.md>).

### Git folder encryption

Azure Databricks encrypts Git folder contents using a default key. Customer-managed keys are only supported for encrypting Git credentials.

### GitHub token storage and access

- The Azure Databricks control plane stores authentication tokens. Employees can only access them through audited temporary credentials.
- Azure Databricks logs token creation and deletion, but not usage. Git operation logging lets you audit token usage by the Azure Databricks application.
- GitHub Enterprise audits token usage. Other Git services might also offer server auditing.

### GPG commit signing

Git folders don't support GPG signing of commits.

### SSH support

Git folders support only HTTPS, not SSH.

### Azure DevOps cross-tenancy errors

When connecting to DevOps in a separate tenancy, you might see `Unable to parse credentials from Azure Active Directory account`. If the Azure DevOps project is in a different Microsoft Entra ID tenancy than Azure Databricks, use an Azure DevOps access token. See [Personal access token](<../get_access_tokens_from_git_provider/_index.md>).
