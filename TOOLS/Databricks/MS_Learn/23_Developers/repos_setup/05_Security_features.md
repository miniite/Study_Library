---
id: "TOOLS/Databricks/MS_Learn/23_Developers/repos_setup/05_Security_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Git integration for Git folders - Security features

[← Configure network connectivity](<04_Configure_network_connectivity.md>) · [overview ↑](<_index.md>) · section 5/5 of [Configure Git integration for Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Configure Git integration for Databricks Git folders, including credentials, network connectivity, and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup](https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Git folders include the following security features to protect your code and credentials:

### Encrypt Git credentials

Use Azure Key Vault to encrypt Git personal access tokens and other Git credentials with your own encryption keys (customer managed keys).

For more information, see [Customer managed keys for encryption](<../../26_Security_compliance/customer_managed_keys.md>).

### Git URL allowlists

Workspace admins can restrict which remote repositories users can access. This helps prevent code exfiltration and enforces use of approved repositories.

If you use Microsoft Entra ID authentication with Azure DevOps, the default allowlist restricts Git URLs to:

- `dev.azure.com`
- `visualstudio.com`

For custom CNAMEs or Git URL aliases, configure a custom allowlist and explicitly add these URLs if you want to work with them.

#### Set up a Git URL allowlist

To configure an allowlist:

1. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
2. Click **Development**.
3. Select a **Git URL allow list permission** option:

   - **Disabled (no restrictions):** No allowlist enforcement.
   - **Restrict Clone, Commit & Push to Allowed Git Repositories:** Restricts all operations to allowlist URLs.
   - **Only Restrict Commit & Push to Allowed Git Repositories:** Restricts only write operations. Clone and pull remain unrestricted.
4. Click the edit icon ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) next to **Git URL allowlist: Empty list**.
5. Enter a comma-separated list of URL prefixes. Databricks uses prefix matching (case-insensitive) to allow repository access. Wildcards aren't supported.

   **Examples:**

   - `https://github.com` - Allows all GitHub repositories
   - `https://github.com/CompanyName` - Restricts to specific organization
   - `https://dev.azure.com/CompanyName` - Restricts to Azure DevOps organization

   Don't enter URLs with user names or authentication tokens, as they might be replicated globally and can block your users from working with Git folders.
6. Click **Save**.

Saving a new list overwrites the existing allowlist. Changes can take up to 15 minutes to take effect.

### Access control

Note

Only the [Premium plan](https://databricks.com/product/pricing/platform-addons) includes access control.

Control who can access Git folders in your workspace by setting permissions. Permissions apply to all content within a Git folder. Assign one of the following permission levels:

- `NO PERMISSIONS`: No access to the Git folder
- `CAN READ`: View files only
- `CAN RUN`: View and run files
- `CAN EDIT`: View, run, and modify files
- `CAN MANAGE`: Full control including sharing and deleting

For detailed information about Git folder permissions, see [Git folder ACLs](<../../26_Security_compliance/access_control/_index.md>).

### Audit logging

When you enable [audit logging](<../../25_Administration/audit_logs_05dc40/_index.md>), Databricks logs all Git folder operations, including:

- Creating, updating, or deleting Git folders
- Listing Git folders in a workspace
- Syncing changes between Git folders and remote repositories

### Secrets detection

Git folders automatically scan code for exposed credentials before commits. It warns you if it detects:

- AWS access key IDs starting with `AKIA`
- Other sensitive credential patterns

## Additional resources

After setting up Git folders, explore these related topics:

- [Create and manage Git folders](<../git_operations_with_repos/_index.md>)
- [What are workspace files?](<../../06_Data_guides/workspace.md>)
- [CI/CD with Databricks Git folders](<../ci_cd.md>)
- [Set up private Git connectivity for Azure Databricks Git folders](<../git_proxy/_index.md>)
- [Create and run your first dbt job](<../../07_Data_Engineering/use_dbt_in_workflows/_index.md>)
- [Collaborate on bundles in the workspace](<../workspace.md>)
