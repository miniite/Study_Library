---
id: "TOOLS/Databricks/MS_Learn/25_Administration/service_principal_acl/01_Service_principal_roles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Roles for managing service principals - Service principal roles

[← overview](<_index.md>) · [Manage service principal roles using the account console →](<02_Manage_service_principal_roles_usi.md>) · section 1/4 of [Roles for managing service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to control access to service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Service principal roles are account-level roles. This means that they only need to be defined once, in your account, and apply across all workspaces. There are two roles that you can grant on a service principal: **Service Principal Manager** and **Service Principal User**.

- **Service Principal Manager** allows you to manage roles on a service principal. The creator of a service principal has the **Service Principal Manager** role on the service principal. Account admins have the **Service Principal Manager** role on all service principals in an account.

Note

If a service principal was created before June 13, 2023, the creator of the service principal does not have the **Service Principal Manager** role by default. If you need to be a manager, ask an account admin to grant you the **Service Principal Manager** role.

- **Service Principal User** allows workspace users to run jobs as the service principal. The job will run with the identity of the service principal, instead of the identity of the job owner.

Users with the **Service Principal Manager** role do not inherit the **Service Principal User** role. If you want to use the service principal to execute jobs, you need to explicitly assign yourself the service principal user role, even after creating the service principal.

Note

Azure Databricks service principal roles do not overlap with Azure roles or Microsoft Entra ID roles. These roles only span the Azure Databricks account.
