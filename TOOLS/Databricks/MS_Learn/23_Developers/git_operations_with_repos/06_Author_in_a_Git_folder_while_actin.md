---
id: "TOOLS/Databricks/MS_Learn/23_Developers/git_operations_with_repos/06_Author_in_a_Git_folder_while_actin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage Git folders - Author in a Git folder while acting as a role

[← Commit and push changes](<05_Commit_and_push_changes.md>) · [Collaborate in Git folders →](<07_Collaborate_in_Git_folders.md>) · section 6/10 of [Create and manage Git folders](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how to create and manage Databricks Git folders, including cloning repositories, branching, committing, pushing, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos](https://learn.microsoft.com/en-us/azure/databricks/repos/git-operations-with-repos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With [RBAC](<../../26_Security_compliance/rbac.md>), you [assume a role](<../../26_Security_compliance/switch_roles.md>) to access data scoped to that role. To author code that reads that data, you assume the role so its data access is in effect, then commit your changes. You can commit either as your own user identity or as the role. The choice determines how your Git provider attributes commits, traded off against how much setup the workflow requires. Both depend on the [role's Git credential](<../repos_setup/_index.md>).

| Approach | Commits attributed to | Trade-off |
| --- | --- | --- |
| [Commit with your user identity](#author-role-user) | You, individually. | More setup: you share the Git folder so it is reachable under both identities, and switch back to your user identity to commit. Works with a read-only role credential. |
| [Commit as the role](#author-role-group) | The role. | Simpler: you stay acting as the role and don't share a folder. Commits carry the role's Git identity, and the role's Git credential must have write access and is shared by everyone who assumes the role. |

### Commit with your user identity

In this approach you commit with your personal Git credential, so your Git provider attributes commits to you. You assume the role only to author against the data the role can access, then switch back to your user identity to commit. Because you author while acting as the role but commit as your user identity, the Git folder must be reachable under both identities. Set this up in one of two ways, which differ in who owns the folder and which direction you share it.

**Option 1: Clone in your home folder and share it with the role**

1. As your user identity (do not assume the role), clone the repository into a Git folder in your home folder (`/Workspace/Users/<your-username>/...`). See [Clone a repo](#clone-repo). The clone uses your personal Git credential, and you own the folder. The role does not need its own Git credential for this option.
2. Grant the role access to the folder (**Can Run**, or **Can Edit** if the role needs to modify files) so you can work in it while acting as the role.
3. [Assume the role](<../../26_Security_compliance/switch_roles.md>), then make your changes in the folder. The role's data access is in effect.
4. Switch back to your user identity, then [commit and push](#commit-push). The commit uses your personal `git_username` and `git_email`.

Because you share the folder from your user identity to the role, [workspace asset sharing controls](<../../26_Security_compliance/sharing_controls.md>) do not affect this option. Those controls restrict only a role from sharing assets outward.

**Option 2: Clone in the role's home folder and share it with your user identity**

1. [Assume the role](<../../26_Security_compliance/switch_roles.md>) and clone the repository into a Git folder in the role's home folder. The clone uses the role's Git credential, which must have at least read access.
2. While acting as the role, grant your user identity access to the folder (**Can Edit**).
3. Make your changes while acting as the role. The role's data access is in effect.
4. Switch back to your user identity. Because you granted your user access, you can reach the folder, so [commit and push](#commit-push) with your personal credential. The commit uses your personal `git_username` and `git_email`.

Because the role shares the folder outward to your user identity, this option does not work if the role is on the [workspace asset sharing controls](<../../26_Security_compliance/sharing_controls.md>) deny list. Use option 1 for those roles.

### Commit as the role

In this approach you clone, author, and commit all while acting as the role. This is the simplest workflow: you don't share a folder or switch identities to commit. It requires the [role's Git credential](<../repos_setup/_index.md>) to have write access, because the workspace UI commits and pushes in a single action.

1. [Assume the role](<../../26_Security_compliance/switch_roles.md>).
2. Clone the repository into a Git folder. Because you are acting as the role, the clone uses the role's Git credential.
3. Make your changes, then [commit and push](#commit-push). The commit uses the role's `git_username` and `git_email`.

Weigh these implications before choosing this approach:

- **Attribution is at the role level.** Commits in your Git provider show the role's Git identity, not the individual author. Azure Databricks audit logs record both `identity_metadata.run_as` (the role) and `identity_metadata.run_by` (you) for commits made through the workspace UI. This does not apply to raw Git commits run from the [Git CLI in a web terminal](#use-git-cli), which Azure Databricks does not attribute to an individual user.
- **The role's Git credential is shared and write-enabled.** Everyone who assumes the role uses the same credential to push, so a leaked or misused token can push, delete branches, or author commits under the role's identity. Because of this, Azure Databricks recommends a read-only group Git credential and the [commit with your user identity](#author-role-user) approach. Use write-enabled credentials only when you accept these trade-offs. See [Token permissions](<../repos_setup/_index.md>). Scope the credential to only the repositories the role needs.

## Pull changes

To pull changes from the remote Git repository, click **Pull** in the Git operations dialog. Notebooks and other files update automatically to the latest version in your remote Git repository. If the changes pulled from the remote repo conflict with your local changes in Azure Databricks, resolve the [merge conflicts](#merge-conflicts).

Important

Git operations that pull upstream changes clear the notebook state. See [Incoming changes clear the notebook state](<../limits/_index.md>).
