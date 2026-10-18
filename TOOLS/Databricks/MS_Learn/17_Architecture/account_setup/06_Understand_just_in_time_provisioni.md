---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/account_setup/06_Understand_just_in_time_provisioni"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 1: Design account and identity strategy - Understand just-in-time provisioning

[← Provision users using automatic identity management](<05_Provision_users_using_automatic_id.md>) · [Account and identity recommendations →](<07_Account_and_identity_recommendatio.md>) · section 6/8 of [Phase 1: Design account and identity strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Design account administration and identity management strategy for your Azure Databricks account, including administrative roles, SSO, and user provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/account-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Just-in-time (JIT) provisioning automatically creates user accounts when users first log in to Azure Databricks using single sign-on (SSO). This streamlines user onboarding by eliminating manual account creation.

**JIT provisioning workflow**

1. User authenticates through SSO identity provider
2. Azure Databricks checks if account exists for authenticated user
3. If no account exists, Azure Databricks provisions new user account using identity provider attributes
4. User gains immediate access to assigned workspaces

**JIT benefits**

- **Automated onboarding**: No manual account creation required for new users.
- **Reduced administrative overhead**: Eliminate account creation tickets and delays.
- **Consistent provisioning**: User details automatically synchronized from identity provider.
- **Improved user experience**: Users access Azure Databricks immediately after authentication.

**JIT design considerations**

- **Workspace assignment**: Plan how new users are assigned to workspaces (for example, manual assignment versus automated group-based assignment).
- **Default permissions**: Define default permissions for newly provisioned users.
- **Attribute mapping**: Ensure identity provider provides accurate user attributes (for example, email, name).

JIT provisioning is enabled by default for accounts created after May 1, 2025.

For detailed JIT provisioning configuration, see [Automatically provision users (JIT)](<../../26_Security_compliance/jit.md>).
