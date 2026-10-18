---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/02_Authentication_and_authorization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - Authentication and authorization

[← Accounts and workspaces](<01_Accounts_and_workspaces.md>) · [Azure Databricks interfaces →](<03_Azure_Databricks_interfaces.md>) · section 2/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes concepts that you need to know when you manage Azure Databricks identities and their access to Azure Databricks assets.

### User

A unique individual who has access to the system. User identities are represented by email addresses. See [Manage users](<../../25_Administration/users/_index.md>).

### Service principal

A service identity for use with jobs, automated tools, and systems such as scripts, apps, and CI/CD platforms. Service principals are represented by an application ID. See [Service principals](<../../25_Administration/service_principals.md>).

### Group

A collection of identities. Groups simplify identity management, making it easier to assign access to workspaces, data, and other securable objects. All Databricks identities can be assigned as members of groups. See [Groups](<../../25_Administration/groups.md>).

### Access control list (ACL)

A list of permissions attached to the workspace, cluster, job, table, or experiment. An ACL specifies which users or system processes are granted access to the objects, as well as what operations are allowed on the assets. Each entry in a typical ACL specifies a subject and an operation. See [Access control lists](<../../26_Security_compliance/access_control/_index.md>).

### Personal access token (PAT)

A personal access token is a string used to authenticate REST API calls, [Technology partners](<../../24_Technology_partners/integrations.md>) connections, and other tools. See [Authenticate with Azure Databricks personal access tokens (legacy)](<../../23_Developers/pat/_index.md>).

Microsoft Entra ID tokens can also be used to authenticate to the REST API.
