---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices_4be761/01_Identities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog best practices - Identities

[← overview](<_index.md>) · [Admin roles and powerful privileges →](<02_Admin_roles_and_powerful_privilege.md>) · section 1/11 of [Unity Catalog best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn best practices for setting up data governance and data isolation in Azure Databricks using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Principals (users, groups, and service principals) must be defined at the Azure Databricks account level in order to be assigned privileges on Unity Catalog securable objects. Databricks recommends that you provision principals to your Azure Databricks account from your identity provider using automatic identity management. If your identity provider does not support automatic identity management, use SCIM provisioning instead.

Best practices:

- Avoid (and turn off existing) workspace-level SCIM provisioning. Provisioning principals directly to a workspace should be reserved for legacy workspaces that are not enabled for Unity Catalog. You should manage provisioning entirely at the account level.
- Define and manage groups in your IdP. They should be consistent with your organizational group definitions.

  Groups behave differently than users and service principals. Although users and service principals that you add to a workspace are automatically synchronized with your Azure Databricksaccount, workspace-level groups are not. If you have workspace-local groups, you should manually migrate them to the account, preferably by replicating them in your IdP (if necessary) and provisioning them to the account.
- Set up groups so that you can use them effectively to grant access to data and other Unity Catalog securables. Avoid direct grants to users whenever possible.
- Use groups to assign ownership to most securable objects.
- Avoid adding users manually, either to the account or the workspace. Avoid modifying groups in Azure Databricks: use your IdP.
- Use service principals to run jobs. Service principals enable job automation. If you use users to run jobs that write into production, you risk overwriting production data by accident.

For more information, see [Manage users, service principals, and groups](<../../25_Administration/users_groups/_index.md>), [Automatic identity management](<../../25_Administration/automatic_identity_management/_index.md>), and [Sync users and groups from Microsoft Entra ID using SCIM](<../../25_Administration/scim.md>).
