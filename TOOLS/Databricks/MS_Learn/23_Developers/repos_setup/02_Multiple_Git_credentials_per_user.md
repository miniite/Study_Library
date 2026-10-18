---
id: "TOOLS/Databricks/MS_Learn/23_Developers/repos_setup/02_Multiple_Git_credentials_per_user"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Git integration for Git folders - Multiple Git credentials per user

[← Prerequisites + Add Git credentials](<01_Prerequisites_Add_Git_credentials.md>) · [Configure Git commit identity →](<03_Configure_Git_commit_identity.md>) · section 2/5 of [Configure Git integration for Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Configure Git integration for Databricks Git folders, including credentials, network connectivity, and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup](https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks lets each user store multiple Git credentials, so you can use different providers or accounts without having to switch credentials.

![Databricks platform-name](<../../_media/linked_accounts_git_folders_62c36e_0c3cb0.png>)

### Select credentials for Git folders

Each Git folder can use a specific credential for Git operations. To change the credential for a Git folder:

1. Open the Git folder and go to the **Git settings** tab.
2. Under **Git credential**, select a credential from the drop-down menu.
3. Click **Save**.

![select a credential](<../../_media/select_credential_a4d6db_940729.png>)

### How default credentials work

Each Git provider supports one default Git credential per user. Databricks automatically uses this default credential for:

- [Jobs](<../../07_Data_Engineering/git/_index.md>)
- [Repos API](https://docs.databricks.com/api/workspace/repos) operations
- Git folder operations (when no specific credential is selected)

The first credential you create for a provider automatically becomes the default. To change your default credential:

1. Go to **User Settings** > **Linked accounts**.
2. Click the kebab ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to the credential that you want to make default.
3. Select **Set as default**.

### Limitations

- Jobs that require a non-default Git credential for a provider must use a service principal.
- The Databricks GitHub App allows only one [linked credential](<../get_access_tokens_from_git_provider/_index.md>).
- Each user can have a maximum of 10 Git credentials.
