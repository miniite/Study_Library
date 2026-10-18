---
id: "TOOLS/Databricks/MS_Learn/23_Developers/repos_setup/03_Configure_Git_commit_identity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Git integration for Git folders - Configure Git commit identity

[← Multiple Git credentials per user](<02_Multiple_Git_credentials_per_user.md>) · [Configure network connectivity →](<04_Configure_network_connectivity.md>) · section 3/5 of [Configure Git integration for Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Configure Git integration for Databricks Git folders, including credentials, network connectivity, and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup](https://learn.microsoft.com/en-us/azure/databricks/repos/repos-setup); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your Git commit identity determines how commits made from Databricks appear in your Git provider. When you commit through Databricks Git folders, your Git provider needs to identify you as the author. Configure your email address so that:

- Commits appear in your Git provider profile
- Your profile picture and name display correctly
- You receive proper credit for contributions
- Team members can track who made each change

### How commit identity works

When you configure Git credentials with an email address:

- **Email:** Becomes the author email (`GIT_AUTHOR_EMAIL` and `GIT_COMMITTER_EMAIL`) for all commits
- **Username:** Becomes the committer name (`GIT_AUTHOR_NAME` and `GIT_COMMITTER_NAME`)

If you don't specify an email address, Databricks uses your Git username as the email. This can prevent proper commit attribution in your Git provider.

**Example commit in Git history:**

```
commit 480ee5b0214e4d46db2da401a83794c5f5c5d375 (HEAD -> main)
Author: GitHub-username <your.email@example.com>
Date:   Fri Sep 26 00:38:23 2025 -0700

    My commit message
```

**Example in Git provider:**

![Git commit showing author identity with username and email](<../../_media/git_commit_author_identity_be8c64_5849b0.png>)

Note

If you created Git credentials before email configuration was available, your email field defaults to your username. Update it to your actual email address for proper commit attribution.

### Commit identity when acting as a role

If your workspace uses [RBAC](<../../26_Security_compliance/rbac.md>), the identity you act as when you commit determines the commit author. Commits you make as your user identity use your personal Git credential, so your Git provider attributes them to you. Commits you make while [acting as a role](<../../26_Security_compliance/switch_roles.md>) use the [role's Git credential](#group-credential), so your Git provider attributes them to the role's Git identity. For how to choose between the two when authoring, see [Author in a Git folder while acting as a role](<../git_operations_with_repos/_index.md>).

### Linked GitHub credentials

If you use linked Git credentials through the [Databricks GitHub app](https://github.com/apps/databricks), Databricks automatically configures your email and Git identity. If your identity isn't set correctly, [Approve the required permissions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2025/october#new-permissions-for-the-databricks-github-app) or re-link your GitHub account for proper permissions.
